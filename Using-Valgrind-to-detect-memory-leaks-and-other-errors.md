The following sequence of commands is useful for running the test suite with valgrind:

```
> ./autogen.sh --prefix=/usr
> make
# The following must pass without errors
> make check
> sudo make install
# Some tests may not pass when running with valgrind, so some test errors are expected:
> sudo SWTPM_EXE="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm" \
    SWTPM_IOCTL="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm_ioctl" \
    SWTPM_BIOS="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm_bios" \
    make check
> grep -E "^==[[:digit:]]" ./tests/*.log

```
