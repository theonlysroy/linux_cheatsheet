# Linux Cheatsheet

A collection of configurations, solution for known issues, useful commands, daily used commands and much more.

| Sl. no. | Issue / use case | Command / Detailed solution |
| --- | --- | --- |
| 1. | Nvidia drivers failed after debian kernel update | [Solution](#nvidia-driver-fixes) |
| 2. | Github ssh and gh setup for fish shell | [Solution](#github-ssh-setup) |
| 3. | XFCE failsafe session restore | [Solution](#xfce-session-restore) |
| --- | --- | --- |

---

### xfce session restore

If modified the `Failsafe` session for reordering the application during startup like removing **xfce4-panel** to use **polybar** we can restore that

```bash
xfconf-query -c xfce4-session -p /sessions/Failsafe -rR

# ~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-session.xml

# xfconf-query -c xfce4-session -lv | grep Failsafe
```

### Github ssh setup

```bash
# create the ssh key
ssh-keygen -t ecdsa -b 384 -C "<email>"

# generate C-shell standard output
eval "$(ssh-agent -c)"

# add to ssh agent
ssh-add ~/.ssh/<ssh_key_name>

# copy public key and add to github
cat ~/.ssh/<ssh_key_name>

# test
ssh -vT git@github.com

# ---
# gh cli auth 
gh auth login

# choose ssh, skip, using browser, connect
```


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
