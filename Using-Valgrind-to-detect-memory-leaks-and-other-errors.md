The following sequence of commands is useful for running the test suite with valgrind:

```
> ./autogen.sh --prefix=/usr
> make
# The following must pass without errors
> make check
> sudo make install
# Some tests may not pass when running with valgrind, so some test errors are expected:
> sudo SWTPM_EXE="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm" SWTPM_IOCTL="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm_ioctl" SWTPM_BIOS="valgrind --leak-check=full -q --track-origins=yes /bin/swtpm_bios" make check
> grep -E "^==[[:digit:]]" ./tests/*.log

```

The following is a known error (in many test cases) caused by glib2:
```
tests/test_encrypted_state.log:==436391== 272 bytes in 1 blocks are possibly lost in loss record 9 of 12
tests/test_encrypted_state.log:==436391==    at 0x4C2EA1E: calloc (vg_replace_malloc.c:711)
tests/test_encrypted_state.log:==436391==    by 0x4011BF1: allocate_dtv (in /usr/lib64/ld-2.26.so)
tests/test_encrypted_state.log:==436391==    by 0x401257D: _dl_allocate_tls (in /usr/lib64/ld-2.26.so)
tests/test_encrypted_state.log:==436391==    by 0x5F60FF9: pthread_create@@GLIBC_2.2.5 (in /usr/lib64/libpthread-2.26.so)
tests/test_encrypted_state.log:==436391==    by 0x551D27F: ??? (in /usr/lib64/libglib-2.0.so.0.5400.3)
tests/test_encrypted_state.log:==436391==    by 0x54FF84E: ??? (in /usr/lib64/libglib-2.0.so.0.5400.3)
tests/test_encrypted_state.log:==436391==    by 0x54FFBCC: ??? (in /usr/lib64/libglib-2.0.so.0.5400.3)
tests/test_encrypted_state.log:==436391==    by 0x54FFD62: g_thread_pool_new (in /usr/lib64/libglib-2.0.so.0.5400.3)
tests/test_encrypted_state.log:==436391==    by 0x404DD5: tpm_start (cuse_tpm.c:420)
tests/test_encrypted_state.log:==436391==    by 0x404DD5: ptm_ioctl (cuse_tpm.c:985)
tests/test_encrypted_state.log:==436391==    by 0x50620D9: ??? (in /usr/lib64/libfuse.so.2.9.7)
tests/test_encrypted_state.log:==436391==    by 0x50637E2: ??? (in /usr/lib64/libfuse.so.2.9.7)
tests/test_encrypted_state.log:==436391==    by 0x50603E2: ??? (in /usr/lib64/libfuse.so.2.9.7)
tests/test_encrypted_state.log:==436391== 
```