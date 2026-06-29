FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG MAKER_VERSION=3.01.04

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            coreutils \
            findutils \
            grep \
            gzip \
            less \
            libx11-6 \
            libxslt1.1 \
            procps \
            sed \
            tar \
            xz-utils; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

ENV MAMBA_DOWNLOAD_THREADS=1
ENV MAMBA_EXTRACT_THREADS=1

RUN set -eux; \
    for attempt in 1 2 3; do \
      micromamba clean -a -y || true; \
      rm -rf /opt/conda/pkgs/*; \
      if micromamba install -y -n base \
          -c conda-forge \
          -c bioconda \
          "maker=${MAKER_VERSION}"; then \
        break; \
      fi; \
      if [ "${attempt}" = "3" ]; then exit 1; fi; \
      sleep 10; \
    done; \
    micromamba clean -a -y; \
    rm -rf \
      /opt/conda/pkgs \
      /opt/conda/include \
      /opt/conda/docs \
      /opt/conda/man \
      /opt/conda/libexec \
      /opt/conda/lib/pkgconfig \
      /opt/conda/share/doc \
      /opt/conda/share/man; \
    find /opt/conda/lib -type f -name '*.a' -delete; \
    find /opt/conda -type d -name '__pycache__' -prune -exec rm -rf {} +

USER root

ENV PATH=/opt/conda/bin:${PATH}
ENV AUGUSTUS_CONFIG_PATH=/opt/conda/config
ENV ZOE=/opt/conda/share/snap
ENV LD_LIBRARY_PATH=/opt/conda/lib

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    if [ ! -d "${ZOE}" ] && [ -d /opt/conda/share/snap ]; then \
      export ZOE=/opt/conda/share/snap; \
      echo "ZOE=${ZOE}" >> /etc/environment; \
    fi; \
    mkdir -p \
      /opt/maker/share/doc/maker \
      /opt/maker/share/licenses/maker \
      /opt/maker/share/testdata; \
    micromamba list -n base > /opt/maker/share/doc/maker/conda-packages.txt; \
    { \
      printf "upstream_repo=https://github.com/Yandell-Lab/maker\n"; \
      printf "upstream_tag=Version_%s\n" "${MAKER_VERSION}"; \
      printf "runtime_source=bioconda::maker=%s\n" "${MAKER_VERSION}"; \
      printf "runtime_package=maker=3.01.04=pl5321h7b50bb2_0\n"; \
      printf "runtime_package_sha256=4fa5132507fc863c5537abca1f2d1f16ac6a86451bbad67da3b650abefa3d0e0\n"; \
      printf "platform_note=The Bioconda maker package is available for linux-64; this TAFFISH image is linux/amd64 only.\n"; \
      printf "image_note=Conda package caches, headers, static libraries, and developer documentation are pruned after install; runtime commands are checked by Dockerfile smoke tests.\n"; \
      printf "database_note=RepeatMasker libraries, RepBase/DFam data, genome inputs, evidence FASTA/GFF3, and trained HMMs are not bundled.\n"; \
      printf "license_note=MAKER upstream permits academic use under its stated terms; commercial use requires a separate license from the upstream authors.\n"; \
    } > /opt/maker/share/doc/maker/source.txt; \
    if [ -d /opt/conda/share/licenses/maker ]; then \
      cp -a /opt/conda/share/licenses/maker/. /opt/maker/share/licenses/maker/; \
    else \
      printf "See https://github.com/Yandell-Lab/maker/blob/Version_%s/LICENSE\n" "${MAKER_VERSION}" > /opt/maker/share/licenses/maker/LICENSE-note.txt; \
    fi; \
    for exe in \
      maker \
      maker2chado \
      maker2eval_gtf \
      maker2jbrowse \
      maker2wap \
      maker2zff \
      maker_functional_fasta \
      maker_functional_gff \
      maker_map_ids \
      fasta_merge \
      gff3_merge \
      ipr_update_gff \
      map_fasta_ids \
      map_gff_ids \
      mpiexec \
      blastn \
      blastx \
      tblastx \
      makeblastdb \
      exonerate \
      RepeatMasker \
      rmblastn \
      snap \
      augustus \
      etraining \
      perl; do \
      test -x "$(command -v "${exe}")"; \
    done

RUN cat > /opt/maker/share/testdata/maker-smoke.sh <<'EOF'
#!/bin/sh
set -eu

tmp="${1:-/tmp/taf-maker-smoke-$$}"
rm -rf "$tmp"
mkdir -p "$tmp"
cd "$tmp"

if ! maker -CTL >/tmp/taf-maker-ctl.log 2>&1; then
  cat /tmp/taf-maker-ctl.log >&2
  exit 1
fi
test -s maker_opts.ctl
test -s maker_bopts.ctl
test -s maker_exe.ctl
grep -F "genome=" maker_opts.ctl >/dev/null
grep -F "protein=" maker_opts.ctl >/dev/null
grep -F "blastn=" maker_exe.ctl >/dev/null
grep -F "exonerate=" maker_exe.ctl >/dev/null
grep -F "RepeatMasker=" maker_exe.ctl >/dev/null

cat > tiny.fa <<'FASTA'
>ctg1
ACGTTGCAAGTCGATCGTACGATGCTAGCTAGGATCCGTTACGATCGATCGTAGCTAGCATCGGATCGAACGTAGC
FASTA

if ! makeblastdb -in tiny.fa -dbtype nucl -out tinydb >/tmp/taf-maker-makeblastdb.log 2>&1; then
  cat /tmp/taf-maker-makeblastdb.log >&2
  exit 1
fi
if ! blastn -query tiny.fa -db tinydb -out blast.out -outfmt 6 -dust no -word_size 7 >/tmp/taf-maker-blastn.log 2>&1; then
  cat /tmp/taf-maker-blastn.log >&2
  exit 1
fi
test -s blast.out
grep -F "ctg1" blast.out >/dev/null

rm -rf "$tmp" /tmp/taf-maker-ctl.log /tmp/taf-maker-makeblastdb.log /tmp/taf-maker-blastn.log
EOF

RUN set -eux; \
    chmod 0755 /opt/maker/share/testdata/maker-smoke.sh; \
    maker -version 2>&1 | tee /tmp/maker-version.txt; \
    grep -Fx "${MAKER_VERSION}" /tmp/maker-version.txt >/dev/null; \
    rm -f /tmp/maker-version.txt; \
    maker -help 2>&1 | grep -F "MAKER is a program that produces gene annotations" >/dev/null; \
    maker -help 2>&1 | grep -F -- "-CTL" >/dev/null; \
    maker2zff 2>&1 | grep -F "maker2zff [options]" >/dev/null; \
    fasta_merge -help 2>&1 | grep -F "fasta_merge -d maker_datastore_index.log" >/dev/null; \
    gff3_merge -help 2>&1 | grep -F "gff3_merge -d maker_datastore_index.log" >/dev/null; \
    { maker_map_ids 2>&1 || true; } | grep -Ei "usage|maker_map_ids" >/dev/null; \
    mpiexec --version 2>&1 | grep -Ei "HYDRA|MPICH|Open MPI" >/dev/null; \
    blastn -version 2>&1 | grep -F "blastn: 2.14.1+" >/dev/null; \
    makeblastdb -version 2>&1 | grep -F "makeblastdb: 2.14.1+" >/dev/null; \
    { exonerate --version 2>&1 || true; } | grep -Ei "exonerate|version" >/dev/null; \
    { RepeatMasker -version 2>&1 || true; } | grep -Ei "RepeatMasker|version" >/dev/null; \
    rmblastn -version 2>&1 | grep -F "rmblastn: 2.14.1+" >/dev/null; \
    { snap 2>&1 || true; } | grep -F "usage:" >/dev/null; \
    { augustus --version 2>&1 || true; } | grep -Ei "AUGUSTUS|version" >/dev/null; \
    perl -MBio::Seq -e 'print "BioPerl\n"' | grep -Fx "BioPerl" >/dev/null; \
    /opt/maker/share/testdata/maker-smoke.sh /tmp/maker-build-smoke; \
    export LD_LIBRARY_PATH="/opt/conda/lib:${LD_LIBRARY_PATH:-}"; \
    : > /tmp/maker-ldd.txt; \
    for exe in \
      maker \
      maker2zff \
      fasta_merge \
      gff3_merge \
      maker_map_ids \
      mpiexec \
      blastn \
      blastx \
      tblastx \
      makeblastdb \
      exonerate \
      RepeatMasker \
      rmblastn \
      snap \
      augustus \
      etraining; do \
      ldd "$(command -v "${exe}")" >> /tmp/maker-ldd.txt 2>&1 || true; \
    done; \
    if grep -F "not found" /tmp/maker-ldd.txt; then exit 1; fi; \
    rm -f /tmp/maker-ldd.txt

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=maker
