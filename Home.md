Welcome to the swtpm wiki! 

[![Build Status](https://travis-ci.org/stefanberger/swtpm.png?branch=master)](https://travis-ci.org/stefanberger/swtpm)
[![Coverage Status](https://coveralls.io/repos/github/stefanberger/swtpm/badge.svg?branch=coverall)](https://coveralls.io/github/stefanberger/swtpm?branch=coverall)
[![Coverity Build Status](https://scan.coverity.com/projects/5068/badge.svg?flat=1)](https://scan.coverity.com/projects/swtpm)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/2662/badge)](https://bestpractices.coreinfrastructure.org/projects/2662)


## Goal

The goal of the swtpm project is to provide a TPM emulator (TPM 1.2 & TPM 2) that can be integrated into virtualized environments, such as virtual machines and containers. So far it has been integrated into [QEMU](https://www.qemu.org/) and as a prototype into [RunC](https://github.com/opencontainers/runc) ([PR](https://github.com/opencontainers/runc/pull/1591)).

Swtpm builds on top of [libtpms](https://github.com/stefanberger/libtpms/wiki) that provides the TPM 1.2 and TPM 2 emulation.

## Security/Trust Model of the software TPM

Since the swtpm is fully implemented in software its security is not as strong as that of a hardware TPM. When the swtpm process is running, process ownership governs who can peek into the process and find secrets there, by hooking gdb to it for example. The persistent state the swtpm keeps is written into files and those are protected by file ownership and file access permission flags. Whoever can access those files can extract its secrets. To protect the state, a user can use a secret to encrypt the state, which will make it more difficult for an administrator to extract secrets from the swtpm's state files but does not prevent the administrator from peeking into the running swtpm process. Running the swtpm in a shielded environment using a technology like Intel's SGX, or AMD's SME, can likely help address this issue.

# Releases

Swtpm releases occur in irregular intervals whenever a set of features warrants a new release. For every release there will be a stable branch, such as for example the v0.2.0 release (git tag) has a stable-0.2.0 git branch to which bug fixes are applied related to bugs found in v0.2.0. If you find a problem in a release version, first try to checkout the code from the stable branch and see whether the problem has already been fixed. Otherwise, file an issue on github along with a description of what the problem is and if you have a patch already, you may send a PR.

# Compile and install on Linux

    # Install dependencies using dnf (RHEL, Fedora)
    sudo dnf -y install libtasn1-devel tpm-tools expect socat python3-twisted fuse-devel glib2-devel gnutls-devel gnutls-utils gnutls
    ./autogen.sh --with-openssl --prefix=/usr
    make -j4
    # Depending on how many CPUs you have, choose the -j parameter 
    # carefully for the next command. The tests work on Raspberry PI 2
    # for example but only if run with '-j1', otherwise timeouts may
    # occur.
    make -j4 check
    sudo make install

### Build a 32 bit version on x86_64 (for testing)

This requires that libtpms has also been compiled for 32bit.

    PKG_CONFIG_PATH=/usr/lib/pkgconfig/ CFLAGS="-m32" ./autogen.sh --with-openssl --prefix=/usr --libdir=/lib
    make clean
    make -j4
    make -j4 check
    sudo make install

# Compile and install on Cygwin

    ./autogen.sh --with-openssl --prefix=/usr --with-tss-user=<your username> --with-tss-group=None
    make -j4
    make -j4 check
    make install

# Compile and install on OpenBSD

    ./autogen.sh --with-openssl --prefix=/usr --without-cuse --with-tss-user=root --with-tss-group=wheel
    gmake -j 4
    # the following solves lazy linking problem...
    sudo gmake install
    gmake check
    sudo gmake install

# Compile on OS X

    # Not familiar with this platform...; libtpms was installed into /User/adminuser/lib
    brew install socat gawk gnutls [...]
    brew tap discoteq/discoteq
    brew install flock
    LDFLAGS="-L/usr/local/opt/openssl/lib -L/Users/adminuser/lib" CFLAGS="-I/usr/local/opt/openssl/include -I/Users/adminuser/include -O2" CC=gcc PKG_CONFIG_PATH=/Users/adminuser/lib/pkgconfig/ ./autogen.sh --prefix=/Users/adminuser/ --with-openssl --with-tss-user=adminuser --with-tss-group=adminuser
    make -j4
    make -j4 check

# Build Deb package (Ubuntu, Debian)

    # At this point libtpms library and development packages should be installed.
    # There should be no libtpms installed in /lib or /lib64 since this may create problems
    # when dh_shlibdeps tries to determine package dependencies
    sudo apt-get -y install  libfuse-dev libglib2.0-dev libgmp-dev expect libtasn1-dev socat tpm-tools python3-twisted gnutls-dev gnutls-bin
    dpkg-buildpackage -us -uc -j$(nproc)

# Build on RHEL 6

RHEL 6 doesn't have a recent version of gnutls and therefore won't be able to build swtpm_cert and the EK and platform certificates cannot be created.
[Install python3](https://www.softwarecollections.org/en/scls/rhscl/rh-python35/) and then configure it as follows:

     scl enable rh-python35 bash
     # libtpms was configured with --libdir=/lib64
     CFLAGS="-O1" PKG_CONFIG_PATH=/lib64/pkgconfig/ ./autogen.sh --prefix=/usr --libdir=/lib64 --without-selinux