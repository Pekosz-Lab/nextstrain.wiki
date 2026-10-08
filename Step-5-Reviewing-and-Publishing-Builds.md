# Step 5: Reviewing & Publishing Builds

### What is this?

Looking at every tree yourself, then uploading it to
Nextstrain by hand.

### Why does it matter?

A tree on nextstrain.org is read by people who trust
it. Problems a computer cannot judge (a strange clade, a sample in the wrong
place, a field that should not be visible) are caught here.

### What do I do?

Open each build locally, work through the checklist, upload
to the private group, check online, and only then (with approval) publish.

> [!IMPORTANT]
> Uploads are **always manual**: never part of a Snakemake rule, a scheduled
> job, or an AI agent's work, public or private.

```mermaid
flowchart TD
    A["Run finished: SUCCESS"] --> B["Open builds locally<br/>auspice view / auspice.us"]
    B --> C{"Review checklist<br/>all OK?"}
    C -->|no| D["Investigate:<br/>Step 3, maintainer"] --> A
    C -->|yes| E["Upload to PRIVATE group<br/>PekoszLab"]
    E --> F["Check online"]
    F --> G{"Public release wanted?"}
    G -->|no| H["Done: record the upload"]
    G -->|yes| I{"PI approval +<br/>GISAID acknowledgement<br/>in description.md?"}
    I -->|no| H
    I -->|yes| J["Upload to PUBLIC group<br/>PekoszLab-Public"] --> H
```

*Every build goes private first. Public release needs a person's approval and
the GISAID acknowledgement.*

## 1. Open the builds locally

> **Auspice** is the tree viewer behind nextstrain.org. Each build is a JSON
> file it reads.

```shell
auspice view --datasetDir auspice/h1n1     # then open http://localhost:4000
auspice view --datasetDir auspice/h3n2
auspice view --datasetDir auspice/vic
```

Or drag a build's JSON and its `_tip-frequencies.json` into
<https://auspice.us> (files stay in your browser).

> [!NOTE]
> Use `auspice view` from the `pekosz-nextstrain` conda environment, not
> `nextstrain view` from the Docker runtime. Under Docker, the viewer runs
> inside a container and the browser often cannot reach its `localhost`
> address, especially on WSL. With conda there is no container: on WSL, open
> <http://localhost:4000> in your normal Windows browser. If the page still
> won't load, use <https://auspice.us>, which needs no local server.
> ([Why conda and not Docker?](Getting-Started#why-conda-and-not-docker))

## 2. Review checklist

- [ ] The run finished `SUCCESS` (`.run/reports/index.md`) with no unexpected failed jobs or warnings ([Step 4](Step-4-Reports-and-Outputs#run-report)).
- [ ] Tip counts are plausible compared with the previous snapshot; big drops are explained by `filter_log.tsv` ([Step 3](Step-3-Filtering-and-Quality-Control#where-did-my-sample-go)).
- [ ] The newest sequencing run appears (color by `sequencing_run`).
- [ ] Vaccine strains appear where expected.
- [ ] Clades and subclades look right (no build entirely "unassigned"; Nextclade dataset updated as expected).
- [ ] No long branches or tips far off the root-to-tip line (Clock view). Candidates for `config/exclude.tsv` are a Tier 2 decision for the maintainer.
- [ ] Dates look right (no future dates, nothing in the 1900s).
- [ ] Colorings and filters show only approved fields: clade, subclade, sequencing run, QC. No patient-level fields (age, sex, location).
- [ ] The surveillance report agrees with the trees.

## 3. Upload to the private group

| Group | Visibility | Use |
|---|---|---|
| [`nextstrain.org/groups/PekoszLab`](https://nextstrain.org/groups/PekoszLab) | Private (group members) | Every new build goes here first |
| [`nextstrain.org/groups/PekoszLab-Public`](https://nextstrain.org/groups/PekoszLab-Public) | Public | Only after review and PI approval |

```shell
nextstrain login        # your own account; never share credentials
```

**All builds** (segments + genome per subtype, to `PekoszLab/seasonal/{subtype}`;
read the script before running it):

```shell
python scripts/nextstrain_upload_private_genomes.py
```

**One build** (name it, and add any [sidecar files](https://docs.nextstrain.org/en/latest/reference/data-formats.html)
such as tip frequencies):

```shell
nextstrain remote upload nextstrain.org/groups/PekoszLab/h3n2/ha \
    auspice/h3n2/ha.json auspice/h3n2/ha_tip-frequencies.json
```

Generic form: `nextstrain remote upload nextstrain.org/groups/PekoszLab/${YOUR_BUILD_NAME} auspice/${YOUR_BUILD_NAME}.json`

## 4. Check online

```shell
nextstrain remote list nextstrain.org/groups/PekoszLab
```

Open each page and repeat a quick look at the checklist.

## 5. Public release (only with approval)

1. Dr. Pekosz approves the public release.
2. `config/description.md` (shown on every Nextstrain page) acknowledges
   GISAID and the originating and submitting laboratories of the
   vaccine-strain sequences, citing the EPI_SET ID. GISAID requires this. The
   trees contain vaccine-strain names, dates and mutations derived from GISAID
   data, but no raw sequences.
3. Upload to `PekoszLab-Public` (helper: `scripts/PUBLIC_nextstrain_upload_genomes.py`,
   which currently has known bugs; see [Roadmap & Known Issues](Roadmap-and-Known-Issues)).

Tanglegrams (two trees side by side) work with the URL pattern
`https://nextstrain.org/groups/{group}/{subtype}/{segment}:groups/{group}/{subtype}/{segment}`,
e.g. <https://nextstrain.org/groups/PekoszLab-Public/seasonal-flu/vic/ha:groups/PekoszLab-Public/seasonal-flu/vic/na>.

## 6. Record the upload

Write down the date, run ID, git commit, destination and your name (lab
notebook or upload log). Nothing records this automatically.

**Never** upload `data/`, `results/`, FASTA or metadata files. Only
`auspice/*.json`.

## Troubleshooting / FAQ

- **`localhost:4000` won't load.** Make sure `auspice view` is still running
  in a terminal with `pekosz-nextstrain` active (not `nextstrain view` inside
  Docker). Otherwise, drag the JSONs into <https://auspice.us>.
- **`nextstrain` asks me to log in every time.** The upload scripts call
  `nextstrain login` themselves; that is expected.
- **Upload refused / permission denied.** Ask the maintainer to add you to the
  group with upload rights.
- **A tree looks wrong after upload.** Upload the corrected JSON to the same
  name; it replaces the old one. Tell anyone who already saw it.
- **I'm not sure something may go public.** Then it does not, until
  Dr. Pekosz says so ([Data Protection](Data-Protection)).

**Next step →** [Best Practices](Best-Practices)
