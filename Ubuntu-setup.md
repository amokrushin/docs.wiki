```
apt-get update && apt-get dist-upgrade -y
```

## Install packages

```
sudo apt-get install -y nano curl
```

## Add user
```
adduser username
usermod -aG sudo username

su username

mkdir ~/.ssh \
&& chmod 0700 ~/.ssh \
&& touch ~/.ssh/authorized_keys \
&& chmod 0644 ~/.ssh/authorized_keys

nano ~/.ssh/authorized_keys
```

## Bash aliases
```
export NCURSES_NO_UTF8_ACS=1
export LC_ALL=en_US.utf8

alias yi='yarn add'
alias yr='yarn remove'
alias yu='yarn upgrade'
alias yui='yarn upgrade-interactive'
alias dc='docker-compose'

alias gs='git status'
alias gd='git diff'
alias gcm='git commit -m'
alias gcam='git commit -am'
alias gco='git checkout'
alias ga='git add'

export EDITOR=nano
```

## Configure SSHD
```
sudo nano /etc/ssh/sshd_config
  set Port <custom port number>
sudo service ssh reload

# exit terminal and check that key authentication works
sudo nano /etc/ssh/sshd_config
  set PermitRootLogin no
  set PasswordAuthentication no
  set UsePAM no
sudo service ssh reload

# change the root password
sudo passwd
```

## Install node.js

```
curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
sudo apt-get install -y nodejs build-essential
```
> https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

## Insall Yarn

```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```
> https://yarnpkg.com/en/docs/install

## GIT

```
sudo apt-get install git -y
git config --global user.name "Anton Mokrushin" \
&& git config --global user.email "anton@mokr.org" \
&& git config --global credential.helper 'store --file ~/.git-credentials'
```

## Docker

https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/

https://docs.docker.com/compose/install/

https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/#configure-docker-with-the-overlay-or-overlay2-storage-driver

```
usermod -aG docker <username>
```

## Config

### ulimit

https://stackoverflow.com/questions/39506149/ubuntu-16-04-systemd-redis-issues-with-ulimit

`/etc/security/limits.conf` append

```
*                soft    nproc           100000
*                hard    nproc           100000
root             soft    nproc           100000
root             hard    nproc           100000
*                soft    nofile          100000
*                hard    nofile          100000
root             soft    nofile          100000
root             hard    nofile          100000
```

`/etc/pam.d/common-session` and `/etc/pam.d/common-session-noninteractive` append

```
session required pam_limits.so
```

## Troubleshooting

> sudo: unable to resolve host ...

```bash
echo $(hostname -I | cut -d\  -f1) $(hostname) | sudo tee -a /etc/hosts
```