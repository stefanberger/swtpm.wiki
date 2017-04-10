# Control Channel Specification

The control channel of the swtpm allows out-of-band control of certain life-cycle operations of the TPM 1.2 and TPM 2 in the swtpm programs. The swtpm data channel on the other hand accepts the plain TPM 1.2 and TPM 2 commands as specified by the Trusted Computing Group and enables TrouserS and other tools to directly talk to the swtpm. This specification focuses on the control channel operations (commansd) and the commands' data structures.

The swtpm control channel supports the following types of operations:

* Indication of implemented control commands
* Initialization of the TPM
* Shutdown of swtpm process
* Stopping the TPM
* Getting the TPM Establishment bit
* Resetting the TPM Establishment bit
* Getting and setting of the TPM state blobs (permanent, volatile, and save state)
* Setting the locality
* Cancellation of an ongoing TPM command
* Getting configuration flags
* Hash operations on PCR 17

Control channel operations are sent over a binary protocol using different types of interfaces as implemented by the swtpm programs. In case of a character device control commands are sent using ioctl and the command code is encoded in the ioctl code. In case a command is sent over a local (Unix) or TCP socket, the command code is found in the first 4 bytes of the packet. Command codes used by an ioctl are prefixed with ```PTM_``` and those used in packets sent over sockets are prefixed by ```CMD_```.

The following describes each of the control channel operations and their request and response packets.

* ```CMD_GET_CAPABILITY / PTM_GET_CAPABILITY:```

   This operation returns bits set in the following data structure:

    ```
    typedef uint64_t ptm_cap;
    ``` 

    The following shows the capability bits and the lists of commands they implement if set:

    * PTM_CAP_INIT: PTM_INIT
    * PTM_CAP_SHUTDOWN: PTM_SHUTDOWN
    * PTM_CAP_GET_TPMESTABLISHED: PTM_GET_TPMESTABLISHED
    * PTM_CAP_SET_LOCALITY: PTM_SET_LOCALITY
    * PTM_CAP_HASHING: PTM_HASH_START, PTM_HASH_DATA, PTM_HASH_END
    * PTM_CAP_CANCEL_TPM_CMD: PTM_CANCEL_TPM_CMD
    * PTM_CAP_STORE_VOLATILE: PTM_STORE_VOLATILE
    * PTM_CAP_RESET_ESTABLISHED: PTM_RESET_ESTABLISHED
    * PTM_CAP_GET_STATEBLOB: PTM_GET_STATEBLOB
    * PTM_CAP_SET_STATEBLOB: PTM_SET_STATEBLOB
    * PTM_CAP_STOP: PTM_STOP
    * PTM_CAP_GET_CONFIG: PTM_GET_CONFIG

* ```CMD_INIT / PTM_INIT:```

    This operation takes the following request and response structure:

    ```
    struct ptm_init {
        union {
            struct {
                uint32_t init_flags; /* see definitions below */
            } req; /* request */
            struct {
                ptm_res tpm_result;
            } resp; /* response */
        } u;
    };

    #define PTM_INIT_FLAG_DELETE_VOLATILE (1 << 0)
    ```

    If the PTM_INIT_FLAG_DELETE_VOLATILE flag is set, any volatile state file read will be deleted.

    The result code indicates success or failure of initializing the TPM.
