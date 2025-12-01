#  Agregar Flathub (si no lo ha hecho)
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Instalar runtime + SDK
```
flatpak install flathub org.freedesktop.Platform//24.08
flatpak install flathub org.freedesktop.Sdk//24.08
flatpak install flathub org.freedesktop.Platform//24.08 org.freedesktop.Sdk//24.08
``` 

# Construir e instalar localmente NixOS for other distros use this command withou "nix-shell -p flatpak flatpak-builder --run \"
``` 
nix-shell -p flatpak flatpak-builder --run \
  "flatpak-builder --user --force-clean build-dir com.veado.veadotubemini.json"
```   
# crear el bundle final NixOS for other distros use this command withou "nix-shell -p flatpak flatpak-builder --run \"
```  
nix-shell -p flatpak flatpak-builder --run \
  "flatpak-builder --repo=repo --force-clean build-dir com.veado.veadotubemini.json && \
   flatpak build-bundle repo veadotube-mini.flatpak com.veado.veadotubemini"
```   

