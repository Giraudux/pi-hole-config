# pi-hole setup

## Raspberry Pi setup

1. Download and install Raspberry Pi OS on the SD card:
```sh
wget https://downloads.raspberrypi.com/raspios_arm64/images/raspios_arm64-2025-10-02/2025-10-01-raspios-trixie-arm64.img.xz
sudo umount /dev/mmcblk0*
xzcat 2025-10-01-raspios-trixie-arm64.img.xz | sudo dd of=/dev/mmcblk0 status=progress conv=fsync bs=64M
```
2. Boot and configure the Raspberry.
   1. Create [/etc/systemd/network/50-livebox-dhcp.network](etc/systemd/network/50-livebox-dhcp.network).
   2. Create [/etc/systemd/system/reboot.timer](etc/systemd/system/reboot.timer).
```sh
# Disable cloud-init
sudo touch /etc/cloud/cloud-init.disabled

# Configure the Raspberry:
# (optional) Enable SSH.
# (optional) Change hostname to pi-hole.
# (optional) Change timezone.
sudo raspi-config

# Update system and install dependencies
sudo apt update
sudo apt -y upgrade
sudo apt -y install systemd-resolved

# Network
sudo disable NetworkManager.service
sudo systemctl enable systemd-networkd.service
sudo systemctl enable systemd-resolved.service

# Schedule weekly reboot
sudo systemctl enable reboot.timer
```
3. Reboot
4. Disable the DHCP server on the Livebox (see Livebox configuration section).
5. Install pi-hole:
   1. Upstream DNS Provider: Custom
   2. Upstream DNS Server: 192.168.1.1
```sh
curl -sSL https://install.pi-hole.net | bash
```

# Livebox configuration

1. Log to http://192.168.1.1 or http://livebox.
2. Go to `Paramètres Avancés` > `Réseau`.
3. Uncheck `Activer le serveur DHCP` and click on `Enregistrer`.