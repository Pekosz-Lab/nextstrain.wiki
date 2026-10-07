# Step 3: Filtering & Quality Control

**What is this?** Every rule that can remove a sequence before it reaches a
tree, and the quality scores behind them.
**Why does it matter?** Low-quality or mislabelled sequences distort trees,
dates and clade frequencies. Filters keep them out, and you need to know
which filter removed a sample when someone asks.
**What do I do?** Nothing during a normal run: filtering is automatic. Use this
page to explain a missing sample, or before proposing a filter change.

```mermaid
flowchart TD
    A["Sequences delivered<br/>(passed lab assembly QC)"] --> B["prepare_source.py<br/>malformed records, controls dropped"]
    B --> C["Ingest<br/>untyped / unresolved subtype → no build"]
    C --> D["Nextclade<br/>clade + QC score per segment"]
    D --> E{"augur filter<br/>coverage ≥ 0.9?<br/>QC good or mediocre?<br/>long enough?<br/>not in exclude.tsv?"}
    E -->|no| X["Removed<br/>reason in filter_log.tsv"]
    E -->|yes| F{"augur refine<br/>within 4 IQD of the<br/>molecular clock?"}
    F -->|no| Y["Pruned from tree"]
    F -->|yes| G["In the build"]
```

*Sequences fall out at three stages: preparation (people and
`prepare_source.py`), ingest, and the augur build. The surveillance report's
QC section counts each stage per run.*

## Stage 1: before ingest

- Sequences that fail the sequencing team's assembly QC are not delivered.
- `scripts/prepare_source.py` leaves out controls and malformed records and
  tells you about each ([Step 1](Step-1-Source-Data-Preparation#reading-the-result)).
- Vaccine headers that do not follow the 7-field format are skipped or
  mis-assigned at ingest, so formatting is effectively a filter.

## Stage 2: during ingest (`ingest.smk`)

| Step | Removes | Where to look |
|---|---|---|
| `flusort` | Segments with no BLAST hit get no type/subtype | `.run/logs/flusort/flusort.log` |
| `upload_jhh.py --require-sequence` | Metadata rows with no sequence for any segment | `.run/logs/upload_genomes/` |
| `upload_vaccine.py` | Vaccine records with fewer than 7 header fields, an invalid segment number, or a type/lineage it cannot map. Yamagata strains are stored but have no build | `.run/logs/upload_vaccines/` |
| `download_segments` | Specimens whose subtype is not exactly `H1N1`, `H3N2` or `Victoria` (e.g. HA-only `H1xx`, NA-only `xxN2`, mixed or untyped) are in **no** build. Incomplete genomes **are** kept in segment builds | `source/flusort_JHH_metadata.tsv`, `subtype` column |
| `download_genomes` | Specimens missing any of the 8 segments (`--complete-genomes`) | `data/{subtype}/genome/metadata.tsv` |

## Stage 3: during the augur build

### Clades and QC with Nextclade

1. **Download datasets.** Each run downloads the latest Nextclade HA and NA
   datasets (rule `fetch_hana_datasets`), so clade and subclade calls stay
   current.
2. **Assign clades.** `nextclade` runs on every segment; `assign_clades`
   copies the **HA** clade/subclade onto every segment's metadata.
3. **Append segment QC.** `merge_quality_metrics` adds that segment's own
   `coverage`, `qc_overallScore` and `qc_overallStatus`.

#### Why Nextclade instead of `augur clades`?

This differs from the standard Nextstrain workflow and is open for
discussion. Nextclade offers:

- **Comprehensive QC metrics** ([details](https://docs.nextstrain.org/projects/nextclade/en/stable/user/algorithm/06-quality-control.html)):
  missing data, problematic sites, private mutations, mutation clusters,
  frameshifts, stop codons.
- **Metadata-centric workflow:** clades are stored in the metadata, so no
  separate `augur clades` step is needed.
- **Built-in glycosylation prediction.**
- **Flexible filtering:** QC metrics can be filtered with
  [`augur filter`](https://docs.nextstrain.org/projects/augur/en/stable/usage/cli/filter.html)
  and inform judgement during analysis.

See the [`augur clades` documentation](https://docs.nextstrain.org/projects/augur/en/stable/usage/cli/clades.html)
for the alternative.

### Segment builds (`segments.smk`)

`augur_filter` keeps a sequence only if **all** of these hold:

| Filter | Value | Set in |
|---|---|---|
| Coverage | `coverage >= 0.9` | `--query` in `segments.smk` |
| QC status | `qc_overallStatus` is `good` or `mediocre` | `--query` in `segments.smk` |
| Minimum length | PB2 2000, PB1 2000, PA 1800, HA 1400, NP 1200, NA 1200, MP 700, NS 700 nt | `min_lengths` in the `Snakefile` |
| Not excluded | ID not in `config/exclude.tsv` (matched on `sample_ID`) | `config/exclude.tsv` |

Every removal and its reason is written to
`results/{subtype}/{segment}/filter_log.tsv`. Then `refine` prunes tips more
than 4 interquartile distances from the molecular-clock expectation
(`--clock-filter-iqd 4`), using the per-segment clock rates in `clock_rate()`
in `segments.smk`.

After filtering, the standard Nextstrain steps run: align, build the raw tree,
refine (time tree), annotate traits, infer ancestral sequences, translate,
and export to Auspice v2.

### Genome builds (`genomes.smk`)

- `genome_clades` joins the HA Nextclade calls to the genome metadata.
- `genome_filter` keeps genomes of **at least 13,000 nt** not listed in
  `config/exclude.tsv` (`results/{subtype}/genome/filter_log.tsv`).
  **No Nextclade QC filter** is applied to genomes.
- `genome_refine` sets no clock filter.

## Where did my sample go?

1. Is it in `source/JHH_metadata.txt`? If not: [Step 1](Step-1-Source-Data-Preparation).
2. What subtype did flusort give it (`source/flusort_JHH_metadata.tsv`)? Not
   exactly `H1N1`/`H3N2`/`Victoria` means no build.
3. Is it in `data/{subtype}/{segment}/metadata.tsv`? (Genome build: all 8
   segments needed.)
4. Search `results/{subtype}/{segment}/filter_log.tsv` for its ID: the
   `filter` column says why.
5. Not in the log but missing from the tree: check the `refine` log
   (`.run/logs/refine/`) for clock-filtered tips.

## Changing a filter (Tier 2)

1. **Agree the change and the reason with the maintainer first**
   ([Best Practices](Best-Practices#change-tiers)).
2. Change it in **one** place and keep copies in sync: the `--query` in
   `segments.smk` must match `qc_min_coverage` / `qc_pass_status` in
   `config/report.yaml`; `min_lengths` lives only in the `Snakefile` (and is
   mirrored in the `SETTINGS` block of `scripts/prepare_source.py` for
   reporting).
3. **`config/exclude.tsv`:** one ID per line, matching `sample_ID`. Add a
   comment line above new entries with the date, your initials and the reason
   (`# 2026-10-07 EA: outside clock bounds in HA and NA builds`); augur
   ignores `#` lines. Never remove an entry without the maintainer.
4. Run [Tutorial 1](Tutorial-1-Your-First-Build) before and after, and
   compare rows in each `filter_log.tsv` and `filtered.tsv`, tips per tree,
   and the report's QC tables. Put the numbers in the pull request.
5. The commit message states the old value, the new value, why, and the
   effect ("H3N2 HA keeps 41 more sequences").

## Troubleshooting / FAQ

- **A whole segment build lost most sequences.** Check Nextclade QC for that
  segment (`results/{subtype}/{segment}/nextclade.tsv`); a dataset change can
  shift scores.
- **Every clade is "unassigned".** The Nextclade HA download failed or
  changed format; check `.run/logs/fetch_hana_datasets/`.
- **Should a long-branch outlier be excluded?** Possibly; it is a Tier 2
  decision for the maintainer ([Step 5](Step-5-Reviewing-and-Publishing-Builds)).

**Next step →** [Step 4: Reports & Outputs](Step-4-Reports-and-Outputs)
