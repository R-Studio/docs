# Distrobox

Use any Linux distribution inside your terminal. Enable both backward and forward compatibility with software and freedom to use whatever distribution you’re more comfortable with. [Distrobox](https://github.com/89luca89/distrobox) uses `podman`, `docker` or [`lilipod`](https://github.com/89luca89/lilipod) to create containers using the Linux distribution of your choice. The created container will be tightly integrated with the host, allowing sharing of the HOME directory of the user, external storage, external USB devices and graphical apps (X11/Wayland), and audio.

## Basic Example

### Create an Ubuntu Distrobox

```bash
# Create a Ubuntu distrobox
distrobox create -n ubuntu-container --image ubuntu:latest

# Enter the Distrobox Container
distrobox enter ubuntu-container

# Inside the Distrobox: Install a GUI app (for example VLC)
sudo apt install vlc
# Inside the Distrobox: You can also install an app using a local package file
sudo apt install ./<YOUR_PACKAGE_NAME>.deb

# Inside the Distrobox: Register a GUI app on your host system
distrobox-export --app vlc

# Inside the Distrobox: Register a CLI tool on your host system
distrobox-export --bin /usr/bin/<BINARY_INSIDE_THE_DISTROBOX> --export-path ~/.local/bin

# Inside the Distrobox: Uunregister a GUI app on your host system
distrobox-export --app vlc --delete

# Stop a running distrobox
distrobox stop ubuntu-container

# *Remove a distrobox
distrobox rm ubuntu-container
```

