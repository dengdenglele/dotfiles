# dotfiles

## aerospace
```bash
ln -s $HOME/dotfiles/aerospace/i3-like-config-example.toml $HOME/.aerospace.toml
```

## bash
```bash
# enable sway to start in TTY1
ln -s $HOME/dotfiles/bash/bash_profile $HOME/.bash_profile
# custom aliases (extends aliases in ~/.bashrc)
ln -s $HOME/dotfiles/bash/bash_aliases $HOME/.bash_aliases
```

## `~/.config` symbolic links
```bash
# dunst (notifications)
ln -s ~/dotfiles/dunst/ $HOME/.config/ 

# foot (terminal)
ln -s ~/dotfiles/foot/ ~/.config/

# fontconfig (specify order of fallback fonts)
# Font Awesome icons are mapped in Unicode Private Use Area (PUA)
# Fonts in PUA are custom, non-standard characters (private code points)
ln -s ~/dotfiles/fontconfig/ ~/.config/

# fuzzel (fuzzy app launcher)
ln -s ~/dotfiles/fuzzel/ ~/.config/

# sway (window manager)
ln -s ~/dotfiles/sway/ ~/.config/

# swaylock (lock screen)
ln -s ~/dotfiles/swaylock/ ~/.config/

## waybar (wayland bar)
ln -s ~/dotfiles/waybar/ ~/.config/

# revert changes
rm ~/.config/dunst
rm ~/.config/foot
rm ~/.config/fontconfig
rm ~/.config/fuzzel
rm ~/.config/sway
rm ~/.config/swaylock
rm ~/.config/waybar
```

## custom scripts
```bash
echo 'export PATH="$PATH:$HOME/dotfiles/bin"' >> ~/.bashrc 
```

## keyd (key remapper)
Install instructions from source are [here](https://github.com/rvaiya/keyd)
```bash
sudo mkdir -p /etc/keyd/
sudo ln -s ~/dotfiles/keyd/default.conf /etc/keyd/default.conf
# revert changes
sudo rm /etc/keyd/default.conf
```

## vim
```bash
ln -s $HOME/dotfiles/vim/vimrc $HOME/.vimrc
# revert changes
rm $HOME/.vimrc # Revert Vim changes
```
