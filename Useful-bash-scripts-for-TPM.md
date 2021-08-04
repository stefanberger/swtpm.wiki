Detect whether a TPM 1.2 is on your system:

```
function is_tpm12()
{
        exec 100<>/dev/tpm0
        /usr/bin/echo -en '\x00\xc1\x00\x00\x00\x0a\x00\x00\x00\xf1' >&100
        res=$(od -t x1 -An <&100)
        exec 100>&-
        [ "${res:0:6}" == " 00 c4" ] && return 0
        return 1
}

if ! is_tpm12; then
        echo "Not a TPM 1.2"
fi
```

Trigger a self-test on a TPM 2 listening on command port 2321 with the `disconnect` flag:

```
swtpm socket \
    --tpmstate dir=/tmp/myvtpm2 \
    --tpm2 \
    --ctrl type=tcp,port=2322 \
    --server type=tcp,port=2321,disconnect \
    --flags not-need-init,startup-clear
```

```

exec 100<>/dev/tcp/localhost/2321
echo -en '\x80\x01\x00\x00\x00\x0b\x00\x00\x01\x43\x01'  >& 100
od -tx1 <&100
exec 100>&-
```