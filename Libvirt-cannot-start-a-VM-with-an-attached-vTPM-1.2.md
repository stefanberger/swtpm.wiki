**Notice: Please follow the below instructions only if there are no members in the `tss` group (`getent group tss`) and if you do not plan to add members to the `tss` group on your host. This will otherwise give them access to the CA's signing key. If this is not the case on your system, then don't enable vTPM 1.2 on it following the below procedure.**

On some distros it is not easily possible to start a VM with an attached vTPM 1.2. This issue is most often related to ownership requirements of `tcsd` for its configuration file and these ownership requirements have to be known by `swtpm` and `libvirt`. The easiest way to find out what ownership requirements `tcsd` has on the configuration is to run the following commands:

```
$ touch /tmp/foo
$ sudo tcsd -f -c /tmp/foobar
TCSD ERROR: TCSD config file (/tmp/foobar) must be user/group root/tss
```

The above is an output from openSUSE and hints at owernership requirements for the `tcsd` config file to be `root:tss`. Now we have to make sure that the `tss` users and group are available on the platform. Typically there is a package available (openSUSE: `system-user-tss`) that creates this user and group. So, swtpm-tools package should depend on this package and we need to install it before we build `swtpm`.

To temporarily work around this issue on distros where no such package is available one could run the following commands:

```
$ id -u tss || sudo groupadd tss
$ id -g tss || sudo useradd -g tss tss
```

We then have to configure swtpm like this:

```
$ ./autogen.sh --prefix=/usr [...] --with-tss-user=root --with-tss-group=tss
```

The other part is to configure libvirt accordingly by editing `/etc/libvirt/qemu.conf` to also reflect the user and group requirements of `tcsd`:

```
# User for the swtpm TPM Emulator
#
# Default is 'tss'; this is the same user that tcsd (TrouSerS) installs
# and uses; alternative is 'root'
#
swtpm_user = "root"
swtpm_group = "tss"
```

Restart libvirt after this edit:

```
$ sudo systemctl restart libvirtd
```

As part of this you may need to fix up the path to the `swptm-localca` to once more reflect this requirements:

```
$ sudo chown -R root:tss /var/lib/swptpm-localca
```
