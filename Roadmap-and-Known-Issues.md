# Roadmap & Known Issues

### What is this?

Where the pipeline came from, what is planned, and known
problems waiting for a fix.

### Why does it matter?

So nobody is surprised by a known bug, and new
contributors can pick something useful to work on.

### What do I do?

Before starting new work, check here; fix items as
separate, reviewed changes ([Best Practices](Best-Practices#change-tiers)) and
update this page.

```mermaid
timeline
    2024-04 : Custom B/Victoria Nextclade datasets
    2024-07 : Influenza A Nextclade datasets
    2024-11 : Builds move to one Snakemake pipeline
    2025-02 : Automated ingest (flusort + fludb), genome builds
    2026-10 : Surveillance report, conda env, run reports, data guard, source_prep
```

*Milestones from the repository history.*

## History

- **2024-11-26:** all builds constructed with a simplified Snakemake pipeline.
- **Commit [`9478cb9`](https://github.com/Pekosz-Lab/nextstrain/commit/9478cb94):**
  ingest automated (flusort typing, fludb upload, per-build downloads);
  manual curation of `sequences.fasta`/`metadata.tsv` no longer needed;
  concatenated genome builds for H1N1 and H3N2.
- **October 2026:** single-script surveillance report (HTML + PowerPoint)
  replacing `build-reports.py`/`render-reports.qmd`; standalone conda
  environment replacing the Nextstrain Docker runtime (local `nextstrain view`
  was hard to reach on `localhost`, especially on WSL, and the Docker image
  may not include the reports' extra dependencies; see
  [Getting Started](Getting-Started#why-conda-and-not-docker)); run provenance and run
  reports; GISAID/JHH data guard; `prepare_source.py` replacing manual source
  preparation; subclade colors matching the official Nextstrain builds
  (`config/{subtype}/colors.tsv`, `scripts/sync_subclade_colors.py`), fixing
  a `colors` setting in `segments.smk` that was never passed to `augur export`.

## Roadmap

- [x] Automated [surveillance report](Step-4-Reports-and-Outputs) (HTML + PowerPoint) for all builds.
- [x] Automated concatenated genome builds for H1N1 and H3N2 (`9478cb9`).
- [ ] t-SNE for all builds with [pathogen-embed](https://pypi.org/project/pathogen-embed/)
  (manuscript: <https://bedford.io/papers/nanduri-cartography/>).
- [ ] Convert legacy Jupyter notebooks in `notebooks/` to marimo.

## Known issues

| Issue | Impact | Suggested fix |
|---|---|---|
| `config/description.md` thanks the Mostafa Lab but does not acknowledge GISAID or the vaccine strains' originating/submitting labs | **Blocks public uploads** until fixed | Add a GISAID acknowledgement with the EPI_SET ID |
| `scripts/PUBLIC_nextstrain_upload_genomes.py` prints "PRIVATE" while uploading to the public group, uploads segments only despite its name, and ends with a stray line that stops it running | Script unusable; misleading | One upload script that asks for confirmation and refuses the public group without an explicit flag |
| Upload scripts call `nextstrain login` themselves | Minor | Log in separately |
| `scripts/download_datasets.py` is not valid Python | None (unused) | Delete or retire to `scripts/depreciated/` |
| No automatic provenance for `source/vaccine.fasta`; Nextclade dataset tags not copied into the run provenance file | Harder to trace a build later | Record by hand ([Best Practices](Best-Practices#data-provenance)); add tags to `onstart` |
| `nextclade/flu/{h1n1,h3n2,vic}/{ha,na}` are tracked but re-downloaded every run | Every run changes tracked files | Ignore downloaded datasets; record their tags instead |
| `ingest.smk` docstring says outputs are "complete only" | Misleading: segment builds include incomplete genomes | Fix the docstring |
| `tutorial/` JHH files are tracked publicly | Must be released samples | Confirm release status |
| Lab SharePoint link and maintainer contact are placeholders | New users can't find data | Fill in [Step 1](Step-1-Source-Data-Preparation#getting-access) and [Home](Home) |

## Troubleshooting / FAQ

- **I found a new bug.** Open a GitHub issue (no data in it!) and add a row
  here.
- **I want to work on a roadmap item.** Check its tier and talk to the
  maintainer first.

**Next step →** [Home](Home)
