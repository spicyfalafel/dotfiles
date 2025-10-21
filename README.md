# dotfiles

Мои конфигурационные файлы для Linux и macOS.

## Содержимое

### Linux (`home/svt/`)

- **Neovim** - [конфигурация Neovim на базе AstroNvim](home/svt/.config/nvim/)
- **Shell** - `.zshrc`, `.vimrc`, `.gitconfig`
- **X11** - `.xprofile` для настройки окружения X11
- **Vimium** - настройки расширения для браузера

### Клавиатурные раскладки

- **[Programmer Colemak](usr/share/X11/xkb/symbols/us#L2326)** - кастомная раскладка клавиатуры для программистов на базе Colemak

### macOS (`mac/`)

- **Karabiner-Elements** - `karabiner.json` для переназначения клавиш на macOS

## Установка

### Neovim

```bash
# Создать симлинк на конфиг Neovim
ln -s ~/dotfiles/home/svt/.config/nvim ~/.config/nvim
```

### Programmer Colemak

```bash
# Скопировать файл раскладки в системную директорию
sudo cp usr/share/X11/xkb/symbols/us /usr/share/X11/xkb/symbols/us

# После этого можно выбрать "English (Programmer Colemak)" в настройках системы
```

### Остальные dotfiles

```bash
# Создать симлинки на конфиги
ln -s ~/dotfiles/home/svt/.zshrc ~/.zshrc
ln -s ~/dotfiles/home/svt/.vimrc ~/.vimrc
ln -s ~/dotfiles/home/svt/.gitconfig ~/.gitconfig
```
