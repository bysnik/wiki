# Aurynk

<ImageZoom src="https://imgproxy.flathub.org/insecure/dpr:1/f:avif/rs:fit:1024:576/aHR0cHM6Ly9kbC5mbGF0aHViLm9yZy9tZWRpYS9pby9naXRodWIvSXNodVNpbmdoU0UuYXVyeW5rL2RjMWJmZGNiODg5NjhiNTg1YTA4YTNhMjFiMzlkNGFmL3NjcmVlbnNob3RzL2ltYWdlLTFfb3JpZy5wbmc" />


## Установка

```bash
flatpak install flathub io.github.IshuSinghSE.aurynk
```

## Что помогло включить передачу звука

Предоставить Flatpak доступ к аудиосистеме хоста:
```bash
flatpak override --user --socket=pulseaudio io.github.IshuSinghSE.aurynk
```

Установить совместимость JACK через PipeWire:
```bash
apt-get install pipewire-jack
```