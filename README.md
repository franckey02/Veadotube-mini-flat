<img width="414" height="318" alt="imagen" src="https://github.com/user-attachments/assets/eab66479-5ff4-45ad-b711-d6d28270365c" />

veadotube mini is a lightweight, easy-to-use pngtuber app. if all you need is a simple program that lets you switch between two images as you talk, then this program is for you!
- easy to setup! select your microphone, add a couple images of your character, and you're already set.
- add some spice to it! add additional images for eye-blinking, use animated images like GIFs, let your avatar shake or jump when they talk, all in one screen.
- add more states! use unlimited additional slots for different expressions, and switch between them through shortcuts using your mouse, keyboard, gamepad, MIDI controller, etc.
- it's integrated! use devices like the Stream Deck (or write your own WebSocket client) to control states and push-to-talk settings.
# INSTALAR VEADOTUBE FLATPAK
```
wget https://github.com/franckey02/Veadotube-mini-flat/raw/refs/heads/main/veadotube-mini.flatpak
flatpak install ./veadotube-mini.flatpak
```  
# COMPILACION DEL FLATPAK
- Agregar Flathub (si no lo has hecho)
``` 
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```  
- Instalar runtime + SDK
```
flatpak install flathub org.freedesktop.Platform//24.08
flatpak install flathub org.freedesktop.Sdk//24.08
flatpak install flathub org.freedesktop.Platform//24.08 org.freedesktop.Sdk//24.08
``` 
- Construir e instalar localmente NixOS for other distros use this command withou "nix-shell -p flatpak flatpak-builder --run \"
``` 
nix-shell -p flatpak flatpak-builder --run \
  "flatpak-builder --user --force-clean build-dir com.veado.veadotubemini.json"
```   
- crear el bundle final NixOS for other distros use this command withou "nix-shell -p flatpak flatpak-builder --run \"
```  
nix-shell -p flatpak flatpak-builder --run \
  "flatpak-builder --repo=repo --force-clean build-dir com.veado.veadotubemini.json && \
   flatpak build-bundle repo veadotube-mini.flatpak com.veado.veadotubemini"
```   

