> Note: This is just a draft I wrote while doing a recent setup. I'll make it pretty later/next time.

From a base Manjaro i3 edition install:

1. Update all packages using _pacman_ (pamac-manager utility).
1. Enable AUR repositories in the pamac-manager utility.
1. Set Zsh as the default `$SHELL` using `chsh -s $(which zsh)`.
1. Log out and log back in to get the default shell.
1. Install `zsh-completions` and `zsh-syntax-highlighting` using pacman.
1. Install [oh-my-zsh](https://ohmyz.sh/) and the [Spaceship prompt](https://denysdovhan.com/spaceship-prompt/).


1. Install `nvm`, `tmux`, `powerline-fonts`, `termite` and `hub` using pacman.
1. Install Neovim (with xclip support) and `python-neovim` using pacman.
1. Install `docker` and `docker-compose` using pacman.
1. Install `backblaze-b2` using pacman.


1. Uninstall Pale Moon browser (`palemoon-bin`) and HexChat using pacman.
1. Install `gnome-screenshot` and Shotwell using pacman.
1. Install Firefox, Inkscape and Blender using pacman.
1. Install `qBittorrent` and uninstall Deluge using pacman.


1. Install `postman-bin` using pacman.
1. Install Code-OSS using pacman.
1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html).
1. Create a new SSH key for GitHub and configure the public key in GitHub.
1. Clone this repo
1. Verify the path at the top of `link` and run the `./link` script.
1. Cross your fingers and reboot. 

AUR packages:
* `postman-bin`
* `dmenu-frecency`
* `backblaze-b2`
* `nvm`

Notes:
* Be sure there is not a `$NVM_DIR` before installing nvm or it won't install correctly. If it exists, it won't create `~/.nvm` and its symbolic links won't be created.
* Miniconda forces its path to be first - in effect, hiding the OS-level install of Python. `dmenu-frecency` needs some dependencies that I can't seem to install in the `base` conda environment. Not yet solved.