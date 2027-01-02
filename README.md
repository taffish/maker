# MAKER

MAKER combines gene predictions and evidence alignments into GFF3 annotations for eukaryotic genomes.

MAKER is developed by the [MAKER project](https://github.com/Yandell-Lab/maker). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `maker` · `3.01.04-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/maker/3.01.04-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/maker) and [GHCR](https://github.com/taffish/maker/pkgs/container/maker).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

MAKER 3.01.04 provides the `maker` genome annotation pipeline for Linux amd64. Pass a helper name after the launcher to select one of these common export and annotation tools.

- **Export and conversion** — `fasta_merge` and `gff3_merge` combine results. `maker2zff` and `maker2jbrowse` convert outputs for other software.
- **Identifiers and descriptions** — `maker_map_ids`, `maker_functional_fasta` and `maker_functional_gff` manage feature IDs and functional descriptions.
- **Additional helpers** — `maker2eval_gtf` and `ipr_update_gff` are included alongside BLAST+, Exonerate, RepeatMasker, RMBlast, SNAP, AUGUSTUS and MPICH.

Production repeat libraries, project data, trained SNAP models, custom AUGUSTUS models, GeneMark and FGENESH are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

> **Before installation:** Check the [component and data terms](#license-and-citation) for this release. The packaging license does not replace those terms.

```sh
taf update
taf install maker 3.01.04-r1
```

## Data and Databases

<details>
<summary>Resources, Databases, and Platform</summary>

The Bioconda MAKER package is currently available for `linux-64`, so this
TAFFISH app publishes `linux/amd64` only. Docker and Podman runs embed
`--platform linux/amd64` in `src/main.taf`; arm64 hosts may use amd64 emulation,
but this is not native arm64 support.

Large or restricted data are not bundled:

- production RepeatMasker libraries, RepBase, and full DFam releases;
- input genomes and evidence files;
- trained SNAP HMMs or custom AUGUSTUS species models;
- optional GeneMark/FGENESH installations;
- project-specific JBrowse/Apollo deployments.

For files outside the current working tree, mount the directory explicitly:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v /data/project:/data/project:rw" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-maker -- \
    /data/project/maker_opts.ctl \
    /data/project/maker_bopts.ctl \
    /data/project/maker_exe.ctl
```

Use `TAFFISH_PODMAN_RUN_ARGS` for Podman and `TAFFISH_APPTAINER_RUN_ARGS` for
Apptainer.

</details>

## Quick Start

Use an empty writable directory so the generated MAKER control files stay separate from existing settings.

```sh
taf-maker-v3.01.04-r1 -- -CTL
```

Review `maker_opts.ctl`, `maker_bopts.ctl` and `maker_exe.ctl` in the working directory. This step generates configuration files only.

## Usage

Access upstream help and version:

```sh
taf-maker -- -help
taf-maker -- -version
```

Create control files in the current directory:

```sh
taf-maker -- -CTL
```

Run MAKER with explicit control files:

```sh
taf-maker -- maker_opts.ctl maker_bopts.ctl maker_exe.ctl
```

Run MAKER through MPI:

```sh
taf-maker mpiexec -n 4 maker maker_opts.ctl maker_bopts.ctl maker_exe.ctl
```

Run helper commands in the same container:

```sh
taf-maker fasta_merge -d genome_master_datastore_index.log
taf-maker gff3_merge -d genome_master_datastore_index.log
taf-maker maker2zff annotations.gff3
taf-maker maker_map_ids --help
```

### Command Mode

TAFFISH tool apps normally support automatic command mode. For non-option
leading commands, `taf-maker <COMMAND> ...` runs that executable inside the
same container.

Use `taf-maker -- -help`, `taf-maker -- -version`, or `taf-maker -- -CTL` when
passing option-leading arguments to the default `maker` command.

Use `taf-maker maker ...` when you want to spell the upstream command
explicitly, and use `taf-maker mpiexec ... maker ...` for MPI launches.

### TAFFISH help

```sh
taf-maker-v3.01.04-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/maker/3.01.04-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `maker_opts.ctl` | Main MAKER run configuration | Created by `maker -CTL`; includes genome, evidence, repeat masking, predictor, and output options. |
| `maker_bopts.ctl` | BLAST/Exonerate filtering options | Created by `maker -CTL`; tune per project. |
| `maker_exe.ctl` | Executable paths | Created by `maker -CTL`; paths may be auto-filled or edited for mounted external tools. |
| `genome=` | Genome FASTA | A clean assembly FASTA is required for real runs. |
| `est=`, `protein=`, `model_gff=`, `pred_gff=` | Evidence or prior annotations | Use files visible inside the selected container backend. |
| Repeat libraries | RepeatMasker data | Production repeat libraries are external data and should be provided deliberately. |

### Output Notes

MAKER writes a run directory named from the genome or selected base name, for
example `genome.maker.output/`. Important outputs commonly include:

- `*_master_datastore_index.log`: index into the nested datastore.
- per-contig GFF3 files under the datastore.
- transcript and protein FASTA files for MAKER and ab initio predictions.
- `maker_opts.log`, `maker_bopts.log`, and `maker_exe.log`.
- intermediate BLAST, Exonerate, RepeatMasker, SNAP, and AUGUSTUS files.

Use `gff3_merge` and `fasta_merge` to collect datastore outputs after a run.

## Technical Details

Release: [v3.01.04-r1](https://github.com/taffish/maker/tree/v3.01.04-r1) · [Package manifest](https://github.com/taffish/maker/blob/6944bf539581c85f4e3879d3e820d8fc9dd4c8a2/taffish.toml) · Image: `ghcr.io/taffish/maker:3.01.04-r1`

<details>
<summary>Package overview</summary>

`maker` packages the MAKER 3 genome annotation pipeline for TAFFISH.

Package identity:

- name: `maker`
- command: `taf-maker`
- kind: `tool`
- version: `3.01.04-r1`
- TAFFISH app license: Apache-2.0
- upstream: <https://github.com/Yandell-Lab/maker>

</details>

<details>
<summary>What This App Packages</summary>

This app wraps MAKER `3.01.04`, a legacy but still widely used annotation
pipeline that combines evidence alignments, repeat masking, and ab initio gene
prediction into GFF3 genome annotations.

The runtime is built from the Bioconda `maker=3.01.04=pl5321h7b50bb2_0`
package because MAKER is an old Perl pipeline with many CPAN and external
program dependencies. The Bioconda package provides a reproducible installed
runtime rather than relying on MAKER's interactive installer or remote CPAN
downloads during TAFFISH runs.

</details>

<details>
<summary>Scope</summary>

This app supports:

- MAKER command lines using `maker`, including `maker -CTL` and normal
  control-file based runs.
- MAKER helper commands such as `fasta_merge`, `gff3_merge`, `maker2zff`,
  `maker_map_ids`, `maker_functional_fasta`, and `maker_functional_gff`.
- Packaged runtime dependencies from Bioconda, including BLAST+, Exonerate,
  RepeatMasker, RMBlast, SNAP, AUGUSTUS, MPICH, Perl, BioPerl, and required
  Perl modules.
- MPI-style invocation through `mpiexec ... maker` when the selected container
  backend and host environment allow it.

This app does not:

- Bundle user genomes, evidence FASTA/GFF3 files, trained predictor models, or
  project-specific configuration.
- Bundle production RepeatMasker libraries such as RepBase or full DFam
  releases.
- Bundle optional non-free/commercial predictors such as GeneMark or FGENESH.
- Replace scientific validation of a real eukaryotic genome annotation run.
- Claim native `linux/arm64` support.

</details>

<details>
<summary>Container Contents</summary>

- `maker`: default MAKER pipeline entrypoint.
- `maker -CTL`: creates `maker_opts.ctl`, `maker_bopts.ctl`, and
  `maker_exe.ctl` in the current working directory.
- `fasta_merge`, `gff3_merge`: MAKER datastore merge helpers.
- `maker2zff`, `maker2eval_gtf`, `maker2jbrowse`, `maker2wap`: conversion and
  downstream integration helpers.
- `maker_functional_fasta`, `maker_functional_gff`, `maker_map_ids`:
  post-processing helpers.
- `blastn`, `blastx`, `tblastx`, `makeblastdb`: BLAST+ tools.
- `exonerate`: evidence alignment dependency.
- `RepeatMasker`, `rmblastn`: repeat masking runtime; production libraries are
  not bundled.
- `snap`, `augustus`, `etraining`: ab initio prediction helpers.
- `mpiexec`: MPI launcher from MPICH.

</details>

<details>
<summary>Boundaries</summary>

This is a tool app for the legacy MAKER pipeline. It keeps MAKER's control-file
model and helper commands intact. It is not a TAFFISH flow with a simplified
domain-level interface, and it does not hide the scientific choices required
for repeat masking, evidence selection, predictor training, or annotation
review.

If a future TAFFISH eukaryotic annotation flow uses MAKER, that flow should
declare its own input/output contract and call this exact MAKER app as one
tool, rather than changing this app into a workflow wrapper.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- `maker -version` bound to `3.01.04`.
- upstream help markers and `-CTL` control-file generation.
- key helper/runtime commands: MPICH, BLAST+, Exonerate, RepeatMasker, RMBlast,
  SNAP, AUGUSTUS, and MAKER merge/conversion helpers.
- a tiny offline BLAST+ database build and query path.

It does not run a full genome annotation and does not download production
RepeatMasker libraries or other external resources. Full scientific validation
should use representative genome, evidence, repeat library, and predictor model
inputs.

</details>

## Troubleshooting

- If MAKER cannot see an input file, mount the host directory into Docker,
  Podman, or Apptainer and use the mounted path in the control files.
- If repeat masking fails, check the RepeatMasker library configuration and
  the paths in `maker_exe.ctl`.
- If SNAP or AUGUSTUS predictor steps fail, confirm that trained models or
  species names exist for the organism and are visible inside the container.
- If MPI runs fail or hang, first test the same control files with a single
  `maker` process, then check the backend-specific MPI/container settings.
- If you need GeneMark or FGENESH, install or mount those tools separately and
  edit `maker_exe.ctl`; they are not bundled here.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Academic/non-commercial MAKER terms; Artistic-2.0 or GPL terms stated upstream; commercial use requires a separate upstream license; bundled dependencies keep their own licenses.

TAFFISH app packaging: Apache-2.0.

Upstream MAKER licensing is layered. The upstream `LICENSE` states that MAKER
is available for academic use under the stated Artistic License 2.0 or GNU GPL
terms, and that commercial use requires a separate license from the upstream
authors. Bundled runtime dependencies keep their own license terms.

Relevant citations:

- Cantarel et al. 2008, MAKER: an easy-to-use annotation pipeline designed for
  emerging model organism genomes. DOI: `10.1101/gr.6743907`.
- Holt and Yandell 2011, MAKER2: an annotation pipeline and genome-database
  management tool for second-generation genome projects. DOI:
  `10.1186/1471-2105-12-491`.

Useful upstream links:

- MAKER GitHub: <https://github.com/Yandell-Lab/maker>
- MAKER 3.01.04 tag: <https://github.com/Yandell-Lab/maker/tree/Version_3.01.04>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
