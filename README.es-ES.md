<div align="center">
  <img src="./assets/repository-images/nord-theme-transparent.png" width="200" height="250">
</div>

# 🏔️ Nord Dotfiles

Estos dotfiles están inspirados en el [Nord Theme](https://www.nordtheme.com/), y están diseñados para ser simples y fáciles de usar.  

![Screenshot](./assets/repository-images/screenshot.png)

## Tabla de Contenidos 📚
- [Características](#features-)
- [Requisitos](#requirements-)
- [Instalación](#installation-)
- [Documentación](#documentation-)
- [Configuraciones externas](#external-configurations-)
- [Contribuir](#contributing-)

## Características 🎨

| **Nombre**  | **Carpeta de Configuración**                                                                          |
|-----------|---------------------------------------------------------------------------------------------------|
| btop++    | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/btop)        |
| cava      | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/cava)        |
| fastfetch | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/fastfetch)   |
| harlequin | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/harlequin)   |
| hypr      | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/hypr)        |
| kitty     | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/kitty)       |
| pipe.sh   | [Ver documentación](#documentation-)                                                              |
| rofi      | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/rofi)        |
| posting   | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/posting)     |
| starship  | [Archivo de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/starship.toml) |
| superfile | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/superfile)   |
| tty-clock | [Ver documentación](#documentation-)                                                              |
| waybar    | [Carpeta de Configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/waybar)      |

*Puedes encontrar muchas otras configuraciones externas basadas en Nord Theme [aquí](#external-configurations-).*

## Requisitos 📦
| **Nombre**  | **Fuentes**                                          | **Requisitos**                                                                                                                                                                                   |
|-----------|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| btop++    | [GitHub](https://github.com/aristocratos/btop)       |                                                                                                                                                                                                    |
| cava      | [GitHub](https://github.com/karlstav/cava)           |                                                                                                                                                                                                    |
| fastfetch | [GitHub](https://github.com/fastfetch-cli/fastfetch) | [`./assets/images/nord-theme.png`](https://github.com/a-lebailly/nord-dotfiles/tree/main/assets/images/nord-theme.png)                                                                             |
| harlequin | [GitHub](https://github.com/tconbeer/harlequin)      |                                                                                                                                                                                                    |
| hypr      | [GitHub](https://github.com/hyprwm/Hyprland)         | [Breeze Cursor](https://github.com/KDE/breeze/tree/master/cursors/Breeze) y [`./assets/images/wallpaper.png`](https://github.com/a-lebailly/nord-dotfiles/tree/main/assets/images/wallpaper.png) |
| kitty     | [GitHub](https://github.com/kovidgoyal/kitty)        | [`./assets/fonts/CaskaydiaCoveNerdFont`](https://github.com/a-lebailly/nord-dotfiles/tree/main/assets/fonts/CaskaydiaCoveNerdFont)                                                                 |
| pipe.sh   | [GitHub](https://github.com/pipeseroni/pipes.sh)     | kitty y su [configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/kitty/)                                                                                                |
| posting   | [GitHub](https://github.com/darrenburns/posting)     |                                                                                                                                                                                                    |
| rofi      | [GitHub](https://github.com/davatorium/rofi)         | [`./assets/fonts/UbuntuNerdFont`](https://github.com/a-lebailly/nord-dotfiles/tree/main/assets/fonts/UbuntuNerdFont)                                                                               |
| starship  | [GitHub](https://github.com/starship/starship)       |                                                                                                                                                                                                    |
| superfile | [GitHub](https://github.com/yorukot/superfile)       |                                                                                                                                                                                                    |
| tty-clock | [GitHub](https://github.com/xorg62/tty-clock)        | kitty y su [configuración](https://github.com/a-lebailly/nord-dotfiles/tree/main/.config/kitty/)                                                                                                |
| waybar    | [GitHub](https://github.com/Alexays/Waybar)          | [`./assets/fonts/UbuntuNerdFont`](https://github.com/a-lebailly/nord-dotfiles/tree/main/assets/fonts/UbuntuNerdFont)                                                                               |

## Instalación 🚀

### Clonar el repositorio :
```bash
git clone https://github.com/a-lebailly/nord-dotfiles.git && cd dotfiles
```

### Copiar los archivos de configuración deseados :
Por ejemplo, si quieres instalar la configuración de `kitty`, puedes copiar el archivo de configuración a tu directorio home.
```bash
cp -r .config/kitty/ ~/.config/
```

## Documentación 📖
- **pipe.sh**: Ejecuta `pipes.sh -p 5 -c 4 -f 100` o añade este alias a tu archivo `.bashrc` o `.zshrc`.
   ```bash
   echo alias pipesh="pipes.sh -p 5 -c 4 -f 100" > ~/.bashrc # o ~/.zshrc
   ```
- **rofi**: Ejecuta `rofi -show drun -theme ~/.config/rofi/config.rasi` para abrir rofi y aplicar el estilo.
- **tty-clock**: Ejecuta `tty-clock -c -C 6` o añade este alias a tu archivo `.bashrc` o `.zshrc`.
   ```bash
   echo alias clock="tty-clock -c -C 6" > ~/.bashrc # o ~/.zshrc
   ```

## Configuraciones externas 🌐

| Nombre     | URL de Configuración                                                     |
|------------|--------------------------------------------------------------------------------|
| firefox    | [URL de Configuración](https://addons.mozilla.org/fr/firefox/addon/nord-firefox/) |
| obsidian   | [URL de Configuración](https://github.com/insanum/obsidian_nord)                  |
| vim/neovim | [URL de Configuración](https://github.com/nordtheme/vim)                          |
| jetbrains  | [URL de Configuración](https://plugins.jetbrains.com/plugin/10321-nord)           |
| vscode     | [URL de Configuración](https://github.com/nordtheme/visual-studio-code)           |

*Puedes encontrar más ports del Nord Theme [aquí](https://www.nordtheme.com/ports).*

## Contribuir 🤝
Siéntete libre de contribuir a este proyecto abriendo un issue o un pull request.  
Antes de cualquier contribución, por favor revisa la paleta de colores de Nord Theme [aquí](https://www.nordtheme.com/docs/colors-and-palettes).
