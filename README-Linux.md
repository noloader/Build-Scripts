# Darwin

The Build-Scripts should work out-of-the-box for modern Linux. Once you run the setup recipes you should be able to build most programs with the scripts.

Modern OpenSSH no longer supports DSA keys by default. Default DSA support was disabled at OpenSSH 7.9. You should ensure you have an Ecdsa or Ed25519 key (or enable DSA keys in `sshd_config`). Also see [OpenSSH Release Notes](https://www.openssh.com/releasenotes.html).

After installing OpenSSH you should also tune `sshd_config` to suit your taste. You can disable password logins, enable public key logins, etc.

## Setup

Once you clone the repo you should perform a one-time setup. The setup installs updated CA certificates and builds a modern Wget. `setup-cacerts.sh` installs a local copy of 11 CA certificates in `$HOME/.build-scripts/cacerts`. They are used to download source code packages for programs and libraries. `setup-wget.sh` installs a local copy of `wget` in `$HOME/.build-scripts/wget`. It is a reduced-functionality version of Wget with only HTTPS, IPv4, IPv6 and large-file support. It is anemic but functional enough to download packages over HTTPS.

```
$ ./setup-cacerts.sh
...

$ ./setup-wget.sh
...
```

You can build the fully-functional version of Wget by running `./build-wget.sh`, but it is not needed for OpenSSH.

## OpenSSH

The following steps should be performed to update OpenSSH. The new OpenSSH is permanently installed at `/opt/ssh` (as opposed to a location like `/usr/local`). `/opt/ssh` will have a standard Linux filesystem below it.

```
$ INSTX_PREFIX=/opt/ssh ./build-openssh.sh
```

After building and installing OpenSSH you have to tell Linux to use it. First, copy the existing OpenSSH server's keys to `/opt/ssh`.  This will avoid an unexpected key change.

```
$ sudo su -
...

# cp /etc/ssh/ssh_host_rsa_key* /opt/ssh/etc/
# cp /etc/ssh/ssh_host_ecdsa_key* /opt/ssh/etc/
# cp /etc/ssh/ssh_host_ed25519_key* /opt/ssh/etc/
```

Second, verify the keys are present:

```
$ ls /opt/ssh/etc/ssh_host_*
/opt/ssh/etc/ssh_host_ecdsa_key
/opt/ssh/etc/ssh_host_ecdsa_key.pub
/opt/ssh/etc/ssh_host_ed25519_key
/opt/ssh/etc/ssh_host_ed25519_key.pub
/opt/ssh/etc/ssh_host_mldsa44_ed25519_key
/opt/ssh/etc/ssh_host_mldsa44_ed25519_key.pub
/opt/ssh/etc/ssh_host_mldsa87_p384_key
/opt/ssh/etc/ssh_host_mldsa87_p384_key.pub
/opt/ssh/etc/ssh_host_rsa_key
/opt/ssh/etc/ssh_host_rsa_key.pub
```

Third, copy the exisiting ssh.service file to ssh-10.service:

```
# cp /lib/systemd/system/ssh.service /lib/systemd/system/ssh-10.service
```

Fourth, edit `ssh-10.service` and change the `Type` from `notify` to `simple`.

Fifth, enable the new `ssh-10` service:

```
# systemctl enable ssh-10
```

Sixth, disable the existing service and socket:

```
# systemctl disable --now ssh.socket ssh.service
```

Finally, reboot the machine with the `reboot` command.
