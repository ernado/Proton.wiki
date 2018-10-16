### Fix for fonts
```bash
export WINEPREFIX=~/.local/share/Steam/steamapps/compatdata/544550/pfx 
export WINEARCH=win64 
export WINEPATH=~/.local/share/Steam/compatibilitytools.d/proton-localbuild/ 
winetricks corefonts
```

## Patch for mouse from AmandaC
```bash
curl -s https://gitlab.darkdna.net/snippets/64/raw | git apply -v --index
```

## Fix for self-compiled proton 
The missing tag.gz and version file.
```bash
cd ~/proton/mybuild/dist/dist
tar -cvzf ~/.local/share/Steam/compatibilitytools.d/proton-localbuild/proton_dist.tar.gz .
cp version ~/.local/share/Steam/compatibilitytools.d/proton-localbuild/
```