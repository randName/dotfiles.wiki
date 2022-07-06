# Stuff

## [`pyenv`](https://github.com/pyenv/pyenv)
[Install](https://github.com/pyenv/pyenv-installer)
```shell
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
```

[prereqs](https://github.com/pyenv/pyenv/wiki/common-build-problems)
```shell
sudo apt-get install make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev libncurses5-dev libncursesw5-dev libffi-dev liblzma-dev
```

## [`nvm`](https://github.com/nvm-sh/nvm)
Install
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

`.zshlocal`
```shell
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$PWD/.nvmrc" ] && nvm use  # activate version if .nvmrc exists
```

## [`rclone`](https://rclone.org/)
[Install](https://rclone.org/install/)
[Google Drive](https://rclone.org/drive/)

## jupyter
`.zshlocal`
```shell
export JUPYTER_CONFIG_DIR=$HOME/.dotfiles/jupyter
```

## to get `~foo`
```shell
hash -d foo=/foo/bar
```

## `$DISPLAY` on WSL
`.zshlocal`
```shell
export DISPLAY=$(grep nameserver /etc/resolv.conf | awk '{print $2}'):0.0
```

## updating a submodule
```shell
git submodule update --remote <submodule_directory>
```