Libvirt has to be appropriately configured to avoid giving users in the `tss` group access to the CA's signing key. Users may be in the `tss` group for giving them access to the TPM devices `/dev/tpm0` and `/dev/tpmrm0`.

To configure libvirt, modify the configuration file `/etc/libvirt/qemu.conf` to the following:

```
[...]
# User for the swtpm TPM Emulator
#
# Default is 'tss'; this is the same user that tcsd (TrouSerS) installs
# and uses; alternative is 'root'
#
swtpm_user = "qemu"
swtpm_group = "qemu"
[...]
```

Now we need to adjust access to the CA's files:

```
chown qemu:root /var/lib/swtpm-localca
chown -R qemu:root /var/lib/swtpm-localca
```

The rationale here is that with the `qemu` user we can drop privileges when libvirt is running `swtpm_setup` and `swtpm`. Besides this only root can ever become the `qemu` user. There should be no reason to add normal user to the `qemu` group.

On systems with swtpm 0.3.x and older, this will now disable the usage of vTPM 1.2. To be able to use a vTPM 1.2, please use swtpm-0.4.0 which can be run by any user.

