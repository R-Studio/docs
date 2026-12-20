## Remove
```bash
sudo pacman -Rns shotcut
sudo pacman -Rns davinci-resolve
sudo pacman -Rns realesrgan-ncnn-vulkan-bin rife-ncnn-vulkan-bin
```

```bash
[2026-07-23T17:57:26+0200] [ALPM] installed qt5-x11extras (5.15.19-1.1)
[2026-07-23T17:57:26+0200] [ALPM] installed qt5-svg (5.15.19+kde+r5-1.1)
[2026-07-23T17:57:26+0200] [ALPM] installed qt5-quickcontrols2 (5.15.19+kde+r5-1.1)
[2026-07-23T17:57:26+0200] [ALPM] installed qt5-multimedia (5.15.19+kde+r2-1.1)
[2026-07-23T17:57:26+0200] [ALPM] installed java-runtime-common (3-6)
[2026-07-23T17:57:26+0200] [ALPM] installed java-environment-common (3-6)
[2026-07-23T17:57:27+0200] [ALPM] installed jdk-openjdk (26.0.1.u8-2)
[2026-07-23T17:57:27+0200] [ALPM] installed apr (1.7.6-1)
[2026-07-23T17:57:27+0200] [ALPM] installed apr-util (1.6.3-2.1)
[2026-07-23T17:57:27+0200] [ALPM] installed libc++abi (22.1.8-1.1)
[2026-07-23T17:57:27+0200] [ALPM] installed libc++ (22.1.8-1.1)
[2026-07-23T17:57:39+0200] [ALPM] installed davinci-resolve (21.0.2-1)
```

## Add to Chezmoi
```bash
flatpak remote-add --if-not-exists flatpark https://dl.flatpark.org/flatpark.flatpakrepo
flatpak install flatpark dev.tabularis.Tabularis

flatpak install --from https://github.com/gxanshu/postcard/releases/latest/download/postcard.flatpakref
flatpak run in.gxanshu.postcard
```

## To Decide
```bash
# Flatpak
org.cutwire.Drift
```


---

### The Fix: Edit the Login Daemon

1. Open your terminal.
    
2. Open the system power configuration file by copying and pasting this command (it will ask for your password):
    
    Bash
    
    ```
    sudo nano /etc/systemd/logind.conf
    ```
    
3. You will see a text file open inside your terminal. Use your **down arrow key** to scroll through the file until you find this exact line:
    
    Plaintext
    
    ```
    #HandleLidSwitch=suspend
    ```
    
4. Use your arrow keys to move the cursor over the `#` symbol.
    
5. Delete the `#` and change the word `suspend` to `ignore`. The line must look exactly like this:
    
    Plaintext
    
    ```
    HandleLidSwitch=ignore
    ```
    
6. Save your changes by pressing **Ctrl + O** (the letter O, not zero), then press **Enter** to confirm.
    
7. Exit the text editor by pressing **Ctrl + X**.


sudo systemctl reload systemd-logind