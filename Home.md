# Stuff

## fonts
The `vim` statusbar uses [Powerline fonts](https://github.com/powerline/fonts)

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

## to get `~foo`
```shell
hash -d foo=/foo/bar
```

## updating a submodule
```shell
git submodule update --remote <submodule_directory>
```

## worktrees

```shell
# wt [-b] <branch>
# Check out a branch into <repo>/.tmp/<branch>, link env files, vp install, cd into it.
wt() {
	local new=0
	while [[ $1 == -* ]]; do
		case $1 in
			-b) new=1 ;;
			*) echo "wt: unknown flag $1" >&2; return 2 ;;
		esac
		shift
	done
	local name=$1
	if [[ -z $name || $# -gt 1 ]]; then
		echo "usage: wt [-b] <branch>" >&2
		return 2
	fi

	# main checkout, even when run from inside another worktree
	local common root
	common=$(git rev-parse --path-format=absolute --git-common-dir) || return
	root=${common:h}
	local dest=$root/.tmp/$name

	# already checked out? just go there
	local existing
	existing=$(git -C "$root" worktree list --porcelain \
		| awk -v b="refs/heads/$name" '/^worktree /{p=substr($0,10)} $0=="branch " b {print p}')
	if [[ -n $existing ]]; then
		echo "wt: entering worktree for '$name'" >&2
		cd "$existing"
		return
	fi

	local args=(worktree add "$dest")
	if (( new )); then
		args+=(-b "$name" "$(git rev-parse HEAD)") # branch from where you are
	else
		args+=("$name") # git DWIM tracks origin/<name> if only the remote has it
	fi
	git -C "$root" "${args[@]}" || return

	# gitignored env files aren't checked out, so symlink them from the main checkout
	local f rel
	find "$root" \( -name node_modules -o -name .tmp -o -name .git \) -prune -o \
		-type f \( -name '.env' -o -name '.env.*' \) ! -name '.env.example' -print |
	while IFS= read -r f; do
		rel=${f#$root/}
		mkdir -p "$dest/${rel:h}"
		[[ -e $dest/$rel ]] || ln -s "$f" "$dest/$rel" && echo "linked $rel" >&2
	done

	cd "$dest" || return
	vp install
}

_wt() {
	local -a branches
	if [[ $words[2] == -b ]]; then
		_arguments '*:new branch name: '
		return
	fi

	_arguments '-b[create a new branch]' '1:branch:->branch'

	if [[ $state == branch ]]; then
		local -a worktrees others
		# branches that already have a worktree (including the main checkout)
		worktrees=(${(f)"$(git worktree list --porcelain 2>/dev/null | sed -n 's#^branch refs/heads/##p')"})
		# everything else: local branches plus remote-only ones (origin/foo -> foo)
		others=(${(f)"$(git for-each-ref --format='%(refname:short)' refs/heads refs/remotes/origin 2>/dev/null \
			| sed 's#^origin/##' | grep -v '^HEAD$' | sort -u)"})
		others=(${others:|worktrees})

		_describe -t worktrees 'worktree' worktrees
		_describe -t branches 'branch' others
	fi
}

compdef _wt wt
```