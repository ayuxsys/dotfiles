## Dotfiles

blah

### Installation

```sh
rm -rf ~/dotfiles && git clone https://github.com/ayuxsys/dotfiles ~/dotfiles --depth=1
```

update `~/.gitconfig`

```ini
[include]
    path = ~/dotfiles/.gitconfig
```

update `~/.bashrc` (or `.zshrc`)

```sh
source ~/dotfiles/.shellrc
```

install zsh

```sh
sudo apt install zsh
git clone "https://github.com/ohmyzsh/ohmyzsh" ~/.oh-my-zsh --depth=1
cp "$HOME/dotfiles/.zshrc" "$HOME/.zshrc"
sudo usermod -s "$(which zsh)" "$USER"
ls ~/.oh-my-zsh/themes/  # for listing available themes
```

in `~/.tmux.conf`

```conf
source-file ~/dotfiles/.tmux.conf
```

#### Prerequisites

- [fzf](https://github.com/junegunn/fzf)
- [bat](https://github.com/sharkdp/bat)
- [fd](https://github.com/sharkdp/fd)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [ffmpeg](https://ffmpeg.org/download.html)
