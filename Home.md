# Misc stuff
## Jupyter
```shell
# .zshlocal
export JUPYTER_CONFIG_DIR=$HOME/.dotfiles/jupyter
```

## [`nvm`](https://github.com/nvm-sh/nvm)
Install
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```

`.zshlocal`
```shell 
export NVM_DIR=$HOME/.nvm
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```