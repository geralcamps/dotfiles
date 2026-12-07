# dotfiles

Mi configuración de `~/.config`.

| Carpeta | Programa |
|---|---|
| `rex/` | Rex (multiplexor de terminal) |
| `zsh/` | zsh con Oh My Zsh y Powerlevel10k |

Los archivos de `zsh/` viven aquí y en la carpeta personal hay enlaces que apuntan a ellos:
`~/.zshrc`, `~/.zprofile` y `~/.p10k.zsh`.

## Instalar en otra Mac

1. Clonar el repo:

   ```sh
   git clone https://github.com/geralcamps/dotfiles.git ~/.config
   ```

   Si `~/.config` ya existe, clona en otra carpeta y copia lo que necesites.

2. Instalar las herramientas de terminal:

   ```sh
   brew install git gh zoxide fzf ripgrep fd eza bat
   ```

3. Instalar Oh My Zsh, el tema y los plugins:

   ```sh
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended --keep-zshrc
   C=${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}
   git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "$C/themes/powerlevel10k"
   git clone https://github.com/zsh-users/zsh-autosuggestions "$C/plugins/zsh-autosuggestions"
   git clone https://github.com/zsh-users/zsh-syntax-highlighting "$C/plugins/zsh-syntax-highlighting"
   ```

4. Crear los enlaces (mueve antes cualquier archivo que ya exista):

   ```sh
   for f in zshrc zprofile p10k.zsh; do ln -sf ~/.config/zsh/$f ~/.$f; done
   ```

5. Abrir una terminal nueva.
