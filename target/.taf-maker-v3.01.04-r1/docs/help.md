taf-maker 3.01.04-r1

Legacy TAFFISH wrapper for MAKER 3.01.04, a genome annotation pipeline that
combines evidence alignments, repeat masking, and ab initio prediction into
GFF3 annotations.

Usage:
  taf-maker [TAF-APP-OPTION]
  taf-maker -- [MAKER-ARGS...]
  taf-maker maker [MAKER-ARGS...]
  taf-maker <COMMAND> [COMMAND-ARGS...]

Wrapper options:
  --help, --version, --compile, and -- are handled by TAFFISH.

Upstream help and version:
  taf-maker -- -help
  taf-maker -- -version
  taf-maker maker -help
  taf-maker maker -version

Common MAKER examples:
  taf-maker -- -CTL
  taf-maker -- maker_opts.ctl maker_bopts.ctl maker_exe.ctl
  taf-maker mpiexec -n 4 maker maker_opts.ctl maker_bopts.ctl maker_exe.ctl

Packaged commands:
  maker                    Default MAKER pipeline entrypoint
  fasta_merge              Merge FASTA outputs from a MAKER datastore
  gff3_merge               Merge GFF3 outputs from a MAKER datastore
  maker2zff                Convert MAKER GFF3/datastore output for SNAP
  maker_map_ids            Generate stable MAKER feature IDs
  maker_functional_fasta   Add functional descriptions to FASTA output
  maker_functional_gff     Add functional descriptions to GFF3 output
  maker2jbrowse            JBrowse conversion helper
  blastn/makeblastdb       BLAST+ search and database tools
  exonerate                Evidence alignment dependency
  RepeatMasker/rmblastn    Repeat masking runtime; production libraries not bundled
  snap                     SNAP predictor
  augustus/etraining       AUGUSTUS predictor and training tools
  mpiexec                  MPI launcher from MPICH

Inputs:
  maker_opts.ctl   Main MAKER configuration created by maker -CTL
  maker_bopts.ctl  BLAST/Exonerate filtering options
  maker_exe.ctl    Executable paths for MAKER dependencies
  genome=          Genome FASTA path in maker_opts.ctl
  est=/protein=    Transcript/protein evidence paths in maker_opts.ctl

Key outputs:
  *.maker.output/                  MAKER run output directory
  *_master_datastore_index.log     Index into the nested datastore
  per-contig *.gff                 GFF3 annotations inside the datastore
  *.transcripts.fasta              Transcript FASTA outputs
  *.proteins.fasta                 Protein FASTA outputs
  maker_opts.log, maker_bopts.log, maker_exe.log

Platform and resources:
  The packaged Bioconda MAKER runtime is linux-64, so this app publishes
  linux/amd64 only. Docker and Podman use --platform linux/amd64; arm64 hosts
  may use emulation, but this is not native arm64 support.

External data and optional tools:
  Production RepeatMasker libraries, RepBase/DFam data, genomes, evidence
  files, trained SNAP HMMs, custom AUGUSTUS species models, GeneMark, and
  FGENESH are not bundled. Mount project data or optional tools explicitly and
  edit maker_opts.ctl / maker_exe.ctl.

Boundaries:
  Packaged: MAKER 3.01.04 from Bioconda plus core runtime helpers such as
  BLAST+, Exonerate, RepeatMasker, RMBlast, SNAP, AUGUSTUS, MPICH, Perl, and
  BioPerl dependencies.
  Not packaged: production repeat databases, restricted/commercial predictors,
  project data, or full scientific validation of an annotation run.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream MAKER: academic/non-commercial terms stated by upstream; Artistic
  License 2.0 or GNU GPL terms are included upstream; commercial use requires
  a separate upstream license. Bundled dependencies keep their own licenses.

Upstream:
  source: https://github.com/Yandell-Lab/maker
  tag:    https://github.com/Yandell-Lab/maker/tree/Version_3.01.04
