FROM opensuse/leap:16.0

WORKDIR /souffle

# Install souffle build dependencies
#
# mcpp is not available in standard openSUSE repositories
RUN zypper --non-interactive refresh
RUN zypper --non-interactive install \
    autoconf \
    automake \
    bash-completion \
    bison \
    cmake \
    doxygen \
    flex \
    gcc-c++ \
    git \
    libffi-devel \
    libtool \
    make \
    ncurses-devel \
    pkg-config \
    python3 \
    rpm-build \
    sqlite3 \
    sqlite3-devel \
    zlib-devel

# Copy everything into souffle directory
COPY . .

ENTRYPOINT ["/bin/bash", "-l", "-c", ".github/images/entrypoint.sh"]
