# oracleflashclone

Scripts to clone complete instance Oracle databases on IBM FlashSystems

## oraclone

This scripts after loading all auxiliary functions connects to an IBM FlashSystems and creates a new snapshot set from a volumegroup fully populated with volumes for Oracle databases mapped to a set of AIX nodes in a cluster. Then maps the volumes to the current AIX system, detects them and tries to enable then for Oracle database server use

### Dependencies

- It needs to run under a user belonging to the `system` AIX group (**root**), better to use root.
- It needs a configuration file that includes the variables

By default it looks for the `/usr/local/bin/default_configuration` file. That file must include, at least:

- **STORAGEDEF**

Name of a host definition in the OpenSSH client configuration file (`~/.ssh/config` by default).

- **VOLUMEGROUP**

Name of a _volume group_ defined on a FlashSystem to be cloned. Can be found using `lsvolumegroup` command.

- **VOLUMEPREFIX**

A prefix used for the names of the volumes in the above named volume group. It's used to filter the volumes when detecting and configuring on AIX.

- **HDISKPREFIX**

After detection, AIX names devices as `hdiskX`. The `HDISKPREFIX` is used to rename devices, like if `HDISKPREFIX=ora` then new disks on AIX would be named `oraLhdiskXX` (where `L` is the first letter of the group of disks, like `f` for `fra` disks).

- **STORAGEHOSTNAME**

Name as the current AIX is named on the FlashSystem storage. If not given, the uppercase short version of the hostname (`hostname -s | tr a-z A-Z`) is used.

```sh

export DEBUG=true|false
export STORAGEDEF=name of storage in ~/.ssh/config
export VOLUMEGROUP=flashsystem volume group to clone
export VOLUMEPREFIX=prefix of the names of the volumes in the volumegroup
export HDISKPREFX=prefix of the names of the hdisk devices
export STORAGEHOSTNAME=client host name of the server in flashsystem

# STORAGEHOSTNAME is optional, if not given it will use the hostname of the
#  AIX server
#
```

#### ~/.ssh/config

The script needs to access the FlashSystem thru SSH without passwords, then needs a minimal configuration including

- **Host STORAGENAME**

That is the name used for the variable `STORAGEDEF` in the configuration

- **Hostname IP_OR_DNS_NAME**

Where the script would be connecting

- **User USERNAME**

What user would be used. It needs admin permissions to create snapshots and map and unmap volumes.

- **IdentityFile FILE**

Private key file to use to impede the use and asking of passwords

Other recommended:

- The use of reusable connections are recommended

---

(c) Ramón Barrios Láscar, 2026
