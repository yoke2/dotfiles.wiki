# Installation  (Ubuntu 18.04)

## Loading dotfiles
- [Reference: fastai dotfiles](https://github.com/fastai/dotfiles)
- Install git: `sudo apt install git`
- Execute commands below
```
echo "alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'" >> ~/.bashrc
source ~/.bashrc
echo ".cfg" >> .gitignore
git clone --bare git@github.com:yoke2/dotfiles.git .cfg/
config checkout
config config --local status.showUntrackedFiles no
```
## Neovim Dependencies
- neovim: refer to [neovim install wiki](https://github.com/neovim/neovim/wiki/Installing-Neovim)
- neovim plugins dependencies
  - neovim python client: `pip install pynvim`
    - Good to install into separate environment and update
      - `let g:python_host_prog = 'path/to/environment/bin/python'`
      - `let g:python3_host_prog = 'path/to/environment/bin/python'`

  - Either rg: refer to [ripgrep github](https://github.com/BurntSushi/ripgrep)
  - or ag: sudo apt install silversearcher-ag
  - universal tags
    - [Reference PPA](https://launchpad.net/~hnakamur/+archive/ubuntu/universal-ctags)
    - `sudo add-apt-repository ppa:hnakamur/universal-ctags`
    - `sudo apt-get update`
  - jedi: `pip install jedi`

## tmux Dependencies
- [Reference stackexchange](https://unix.stackexchange.com/questions/318281/how-to-copy-and-paste-with-a-mouse-with-tmux)
- tmux: `sudo apt install tmux`
- tmux-related dependencies
  - xclip: sudo apt install -y xclip
