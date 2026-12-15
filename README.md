# vscode_amiga_asm_ks13_cfg
A collection of files to configure VSCode Amiga Assembly to match KS 1.3 style.

VScode extensions needed:  https://github.com/prb28/vscode-amiga-assembly  -  https://github.com/be5invis/vscode-custom-css

How to use files:

M68k-Assembly.tmLanguage.json > **Not needed anymore with Amiga Assembly 1.9.0 or newer**, skip it: settings.json now supports the grammar shipped with the extension. Only for older versions: replaces https://github.com/prb28/vscode-amiga-assembly/blob/master/syntaxes/M68k-Assembly.tmLanguage.json - This file has modification to separate Data and Address registers from variables, enabling them to be styled separately. Also to separate instructions from opcodes sizes, enabling ".B", ".W", ".L" and ".S" extensions to be styled with different colors from instructions. 

settings.json > VScode config, adjust as needed. Here styles are set so that some new classes area added to the markup, allowing custom css from next file to be applied.

custom.css > copy anywhere and adjust previous file accordingly ("vscode_custom_css.imports" path), then run "Reload Custom CSS and JS" from the command palette and restart VScode. Run it again after every change to this file and after every VScode update.

TOPAZPLUS_A1200_V1.0.TTF install it, this comes from https://github.com/rewtnull/amigafonts

NOTES:

- Amiga Assembly 1.9.0 has a new grammar with different scope names, and every extension update overwrites a replaced M68k-Assembly.tmLanguage.json. This is why colors and backgrounds were lost after updating. The new scopes are now in settings.json.
- Custom CSS and JS Loader 7.5.1 loads custom.css before VScode's own token colors, so plain ".mtkN" rules don't win anymore. Rules now start with [data-mode-id="m68k"], which also limits them to asm files.
- The ".mtkN" numbers depend on the color theme: keep "Default High Contrast" as in settings.json.
- The new grammar has a single scope for all registers, so Data and Address registers (and SP, PC, SR...) share the same style.
- Previews are from the first version: registers now have black text in an orange box instead of being underlined. The underline is still in custom.css, commented out.

PREVIEWS:

![alt text](https://github.com/KONEY/vscode_amiga_asm_ks13_cfg/blob/main/AMIGA_VSCODE_ASM_PREVIEW_1.png?raw=true)
![alt text](https://github.com/KONEY/vscode_amiga_asm_ks13_cfg/blob/main/AMIGA_VSCODE_ASM_PREVIEW_2.png?raw=true)
![alt text](https://github.com/KONEY/vscode_amiga_asm_ks13_cfg/blob/main/AMIGA_VSCODE_ASM_PREVIEW_3.png?raw=true)
