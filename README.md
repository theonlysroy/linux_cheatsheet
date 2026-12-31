# Linux Cheatsheet

A collection of configurations, solution for known issues, useful commands, daily used commands and much more.

| Sl. no. | Issue / use case | Command / Detailed solution |
| --- | --- | --- |
| 1. | Nvidia drivers failed after debian kernel update | [Solution](#nvidia-driver-fixes) |
| 2. | | |


### Nvidia driver fixes

This guide assumes the setup was done with `extrepo` and using the Nvidia driver pinning version from the official _Nvidia Unix drivers_ list.

```bash
# to update the linux headers after the kernel upgrade
version=$(uname -r)
sudo apt install linux-headers-amd64 linux-headers-${version}

# check after the installation the dkms status
# if the status says `installed` for the current version then its good to go
dkms status

# check if nvidia-smi working immediately
# if working then just reboot and its good to go
nvidia-smi

# reboot
# after reboot remove any existing kernel package
sudo apt autoremove

# -------------------------------------
# if secure boot enabled and the MOK key already generated using mokuti, this step will be automatically done
mokutil --import
```
