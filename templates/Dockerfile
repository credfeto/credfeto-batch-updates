FROM debian:trixie-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979

WORKDIR /usr/src/app

COPY updater .
COPY healthcheck .
COPY install-dotnet .
COPY optimise-git .
COPY setup-git .
COPY setup-gpg .
COPY setup-certificates .
COPY updater-common .
COPY certs ./certs

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install prerequisites.
# Note fonts required for SixLabours.Fonts; ttf-mscorefonts-installer is in
# Debian's contrib component, which debian:trixie-slim does not enable.
# The libraries the .NET runtime needs (formerly supplied by the
# mcr.microsoft.com/dotnet/runtime-deps image) are listed explicitly:
# libc6, libgcc-s1, libicu76, libssl3t64, libstdc++6, tzdata, zlib1g.
# Package versions are not pinned (DL3008): Debian replaces revisions in
# place, so an exact pin would break the build on every base image update.
# hadolint ignore=DL3008
RUN \
    sed -i 's/^Components: main$/Components: main contrib/' /etc/apt/sources.list.d/debian.sources && \
    grep -q '^Components: main contrib$' /etc/apt/sources.list.d/debian.sources && \
    apt-get update && \
    apt-get upgrade -y && \
    echo ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true | debconf-set-selections && \
    apt-get install -y ttf-mscorefonts-installer --no-install-recommends && \
    apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        curl \
        git \
        gnupg \
        jq \
        libc6 \
        libgcc-s1 \
        libicu76 \
        libssl3t64 \
        libstdc++6 \
        openssh-client \
        procps \
        sudo \
        tzdata \
        zlib1g && \
    apt-get autoremove -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Fail the build immediately if any of these did not actually get installed
# (e.g. a Recommends silently dropped by --no-install-recommends), rather
# than discovering it later as an opaque runtime failure.
# hadolint ignore=DL3001
RUN \
    ssh -V && \
    gpg --version && \
    jq --version && \
    git --version && \
    command -v pidof && \
    find /usr/share/fonts/truetype/msttcorefonts -iname 'arial*.ttf' | grep -q .

# Install custom CA certificates for internal package feeds into the
# system trust store at build time, avoiding the need for runtime write
# access to /usr/share/ca-certificates etc. under a read-only rootfs.
RUN \
    mkdir -p /usr/share/ca-certificates/local && \
    mkdir -p /usr/local/share/ca-certificates/local && \
    for cert in certs/*.crt; do \
        name=$(basename "$cert"); \
        cp "$cert" "/usr/share/ca-certificates/local/$name"; \
        cp "$cert" "/usr/local/share/ca-certificates/local/$name"; \
        echo "local/$name" >> /etc/ca-certificates.conf; \
    done && \
    update-ca-certificates --verbose --fresh && \
    rm -rf certs

# Add updater user with a stable uid/gid so host-provisioned bind-mount
# directories can be chowned to a known, fixed owner rather than whatever
# the base image happened to have free at build time.
RUN \
    groupadd \
           --gid 20000 \
           "updater" && \
    useradd \
           --uid 20000 \
           --gid 20000 \
           --create-home \
           --system \
           --shell /bin/bash \
           --home-dir /local \
           --comment "Template updater" \
           "updater" && \
    echo 'updater ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/01_updater

# hadolint ignore=DL3066
USER updater

RUN \
    mkdir -p /local/tracking && \
    mkdir -p /local/work && \
    mkdir -p /local/work/tmp && \
    mkdir -p /local/dotnet && \
    mkdir -p /local/.ssh && \
    mkdir -p /local/.gnupg && \
    mkdir -p /local/downloads

ENTRYPOINT [ "/usr/src/app/updater" ]

ENV DOTNET_CHANNELS="$DOTNET_CHANNELS"
ENV REPOS_LIST="$REPOS_LIST"
ENV PACKAGES="$PACKAGES"
ENV TEMPLATE="$TEMPLATE"
ENV RELEASE="$$RELEASE"
# NuGet/dotnet compatibility probes write scratch files under TMPDIR; point
# it at the bind-mounted work cache so they don't accumulate unbounded in
# the container's own writable layer on the host root filesystem (issue:
# inode exhaustion on dev-upgrader-01 from leaked restore-probe temp dirs).
ENV TMPDIR=/local/work/tmp
# No phoning home: the .NET CLI sends usage telemetry to Azure Application Insights on every
# command, and the AWS SDK credential chain probes the cloud instance-metadata endpoint
# (169.254.169.254), which does not exist here.
ENV DOTNET_CLI_TELEMETRY_OPTOUT=1
ENV DOTNET_NOLOGO=1
ENV DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1
ENV AWS_EC2_METADATA_DISABLED=true

HEALTHCHECK --interval=5s --timeout=2s --retries=3 --start-period=60s CMD [ "/usr/src/app/healthcheck" ]
