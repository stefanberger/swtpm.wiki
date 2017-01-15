Welcome to the swtpm wiki!

## To-do list

- Logging: allow setting log level via command line; log commands, debugging output, etc.
- tests: Under rare circumstance a command like 'exec 100<>/dev/tpm1' may try to open /dev/tpm1 that doesn't exist. In this case a file with name /dev/tpm1 will be created by that command and this file will then never become a chardevice again unless one reboots the machine; all CUSE and vTPM proxy test need to have their cleanup function extended to make sure that the device they tried to access is not a file and in case it is a file remove that file
- TPM 2 preview branch: Replace the TPM 2 commands created using bash in src/swtpm_setup/swtpm_setup.sh.in with invocations of command line utilities from a TPM 2 TSS available on the distros we care about (packages must be available).
