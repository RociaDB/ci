# L'image des runners jetables `rocia2` (ARC, sur le cluster Kubernetes des runners).
#
# Tout ce qu'un job Rust réinstallait à chaque fois est posé ici une fois : la
# chaîne Rust, les outils cargo du gate de qualité et sccache. Les actions de
# mise en place des workflows (dtolnay/rust-toolchain, taiki-e/install-action)
# trouvent alors leurs outils déjà là.
#
# Cette image se construit et se pousse à la main, par le propriétaire — elle
# télécharge, et son étiquette se pose ensuite dans le values.yaml des runners :
#
#   docker build -t ghcr.io/rociadb/arc-runner:1.1.0 runner/
#   docker push ghcr.io/rociadb/arc-runner:1.1.0
#
# Elle ne contient aucun secret : l'adresse du cache et ses identifiants
# arrivent par l'environnement du pod (docs/acceleration.md, décision 2).
FROM ghcr.io/actions/actions-runner:2.339.1

USER root
# clang et openssl : rocia-db-core compile RocksDB avec clang, et ses scripts
# de test émettent une autorité de certification avec openssl. jq et python3 :
# lus par les workflows et par les scripts des dépôts.
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential pkg-config libssl-dev cmake clang \
      protobuf-compiler libprotobuf-dev \
      curl git ca-certificates unzip openssl jq python3 \
    && rm -rf /var/lib/apt/lists/*

# docker compose : l'image de base porte le client docker et buildx, pas
# compose, et les scripts de rocia-db-core montent TiKV et Valkey avec lui —
# sans ce greffon, `docker compose up -d` tombe sur « unknown shorthand flag »
# (vu le 19 décembre 2026 sur RociaDB/rocia-db-core#154).
ARG COMPOSE_VERSION=v5.8.1
RUN mkdir -p /usr/local/lib/docker/cli-plugins \
    && curl -fsSL "https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/docker-compose-linux-x86_64" \
         -o /usr/local/lib/docker/cli-plugins/docker-compose \
    && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# mise (binaire global)
RUN curl -fsSL https://mise.run | MISE_INSTALL_PATH=/usr/local/bin/mise sh

USER runner
ENV MISE_DATA_DIR=/home/runner/.local/share/mise \
    PATH=/home/runner/.cargo/bin:/home/runner/.local/share/mise/shims:$PATH

# La chaîne Rust, avec ce que le gate demande : rustfmt, clippy, les outils
# LLVM de la couverture, et les deux cibles musl de la compilation croisée.
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --no-modify-path --profile minimal --default-toolchain stable \
          --component rustfmt,clippy,llvm-tools-preview \
          --target x86_64-unknown-linux-musl,aarch64-unknown-linux-musl

# Les outils cargo, en binaires publiés (les compiler prendrait un quart d'heure).
RUN curl -L --proto '=https' --tlsv1.2 -sSf \
      https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh | bash \
    && cargo binstall --no-confirm \
         sccache cargo-nextest cargo-llvm-cov cargo-deny cargo-zigbuild \
    && rm -rf /home/runner/.cargo/registry
