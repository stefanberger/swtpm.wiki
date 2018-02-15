Welcome to the swtpm wiki!

## Goal

The goal of the swtpm project is to provide a TPM emulator (TPM 1.2 & TPM 2) that can be integrated into virtualized environments, such as virtual machines and containers. So far it has been integrated into [QEMU](https://www.qemu.org/) and as a prototype into [RunC](https://github.com/opencontainers/runc) ([PR](https://github.com/opencontainers/runc/pull/1591)).

Swtpm builds on top of [libtpms](https://github.com/stefanberger/libtpms/wiki) that provides the TPM 1.2 and TPM 2 emulation.

## To-do list

- TPM 2 preview branch: Replace the TPM 2 commands created using bash in src/swtpm_setup/swtpm_setup.sh.in with invocations of command line utilities from a TPM 2 TSS available on the distros we care about (packages must be available for current versions).


# Compile and install on Linux

    sudo dnf builddep dist/swtpm.spec
    ./bootstrap.sh
    ./configure --with-openssl --prefix=/usr
    make -j4
    # Depending on how many CPUs you have, choose the -j parameter 
    # carefully for the next command. The tests work on Raspberry PI 2
    # for example but only if run with '-j1', otherwise timeouts may
    # occur.
    make -j4 check
    sudo make install

### Build a 32 bit version on x86_64 (for testing)

This requires that libtpms has also been compiled for 32bit.

    ./bootstrap.sh
    CFLAGS="-m32" ./configure --with-openssl --prefix=/usr --libdir=/lib
    make clean
    make -j4
    make -j4 check
    sudo make install

# Compile and install on Cygwin

    ./bootstrap.sh
    ./configure --with-openssl --prefix=/usr
    make -j4
    make -j4 check
    make install

# Compile and install on OpenBSD

    ./bootstrap
    CFLAGS="-O2" ./configure --with-openssl --prefix=/usr --without-cuse --with-tss-user=root --with-tss-group=wheel
    gmake -j 4
    # the following solves lazy linking problem...
    sudo gmake install
    gmake check
    sudo gmake install
