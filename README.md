<div align="center">

# ✨ dotfiles

**Mi configuración de terminal para macOS**

Rex · zsh · Oh My Zsh · Powerlevel10k · Catppuccin Mocha

![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![zsh](https://img.shields.io/badge/shell-zsh-F15A24?style=flat-square&logo=gnubash&logoColor=white)
![Homebrew](https://img.shields.io/badge/Homebrew-FBB040?style=flat-square&logo=homebrew&logoColor=black)
![Catppuccin](https://img.shields.io/badge/tema-Catppuccin%20Mocha-cba6f7?style=flat-square)

<br>

<img src="assets/terminal.png" alt="Mi terminal: prompt Powerlevel10k, eza y bat con el tema Catppuccin Mocha" width="800">

</div>

---

## 📦 Qué hay dentro

```
~/.config
├── rex/
│   └── init.lua      # atajos de teclado de Rex
└── zsh/
    ├── zshrc         # → ~/.zshrc     (Oh My Zsh, plugins, alias, herramientas)
    ├── zprofile      # → ~/.zprofile  (Homebrew en el PATH)
    └── p10k.zsh      # → ~/.p10k.zsh  (diseño del prompt Powerlevel10k)
```

Los archivos de `zsh/` viven en este repo. En la carpeta personal hay enlaces simbólicos que apuntan a ellos, así que cualquier cambio queda versionado.

## 🧰 Herramientas

| Herramienta | Sustituye a | Para qué |
|---|---|---|
| [zoxide](https://github.com/ajeetdsouza/zoxide) | `cd` | Saltar a carpetas frecuentes por parte de su nombre |
| [fzf](https://github.com/junegunn/fzf) | — | Búsqueda difusa de historial, archivos y carpetas |
| [ripgrep](https://github.com/BurntSushi/ripgrep) | `grep` | Buscar texto dentro de archivos, muy rápido |
| [fd](https://github.com/sharkdp/fd) | `find` | Buscar archivos por nombre |
| [eza](https://github.com/eza-community/eza) | `ls` | Listados con iconos, colores y estado de git |
| [bat](https://github.com/sharkdp/bat) | `cat` | Ver archivos con resaltado de sintaxis |

Plugins de zsh: `git`, [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) y [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting).

## ⌨️ Chuleta

| Atajo o comando | Qué hace |
|---|---|
| `z rex` | Salta a la carpeta frecuente que coincida con «rex» |
| `zi` | Elige una carpeta frecuente de una lista |
| <kbd>ctrl</kbd> + <kbd>r</kbd> | Busca en el historial de comandos |
| <kbd>ctrl</kbd> + <kbd>t</kbd> | Busca un archivo e inserta su ruta (con vista previa) |
| <kbd>alt</kbd> + <kbd>c</kbd> | Busca una carpeta y entra en ella |
| `ls` · `ll` · `la` · `lt` | Lista normal · detallada · con ocultos · en árbol |
| `cat archivo` | Muestra el archivo con colores |
| `rg texto` | Busca «texto» en los archivos de la carpeta actual |
| `fd nombre` | Busca archivos cuyo nombre contenga «nombre» |

¿Necesitas el `ls` o el `cat` de siempre? Usa `command ls` o `command cat`.

## 🚀 Instalar en una Mac nueva

**1. Homebrew y herramientas**

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git gh zoxide fzf ripgrep fd eza bat
```

**2. Clonar el repo**

```sh
git clone https://github.com/geralcamps/dotfiles.git ~/.config
```

> Si `~/.config` ya existe, clona en otra carpeta y copia lo que necesites.

**3. Oh My Zsh, tema y plugins**

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended --keep-zshrc
C=${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "$C/themes/powerlevel10k"
git clone https://github.com/zsh-users/zsh-autosuggestions "$C/plugins/zsh-autosuggestions"
git clone https://github.com/zsh-users/zsh-syntax-highlighting "$C/plugins/zsh-syntax-highlighting"
```

**4. Enlazar la configuración de zsh**

```sh
for f in zshrc zprofile p10k.zsh; do ln -sf ~/.config/zsh/$f ~/.$f; done
```

> `ln -sf` reemplaza los archivos que ya existan. Haz una copia antes si te importan.

**5. Abrir una terminal nueva** 🎉

Para que los iconos se vean bien, usa una fuente [Nerd Font](https://www.nerdfonts.com/), por ejemplo *MesloLGS Nerd Font Mono*.

## 🔒 Qué no se sube

El `.gitignore` funciona como lista blanca: todo se ignora salvo `rex/`, `zsh/` y `assets/` (la captura de este README). Así nunca se suben por accidente sesiones, tokens (`gh/`) ni el historial de comandos.
