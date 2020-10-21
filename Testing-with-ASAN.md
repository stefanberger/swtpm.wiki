## Fedora

libtpms configure line: `CFLAGS="-fsanitize=address -g -fno-omit-frame-pointer -fno-sanitize-recover" LIBS="-lasan" ./autogen.sh --prefix=/usr --with-tpm2 --with-openssl`

swtpm configure line: `CFLAGS="-fsanitize=address -g -fno-omit-frame-pointer -fno-sanitize-recover" LIBS="-lasan"  ./autogen.sh --prefix=/usr --without-seccomp`