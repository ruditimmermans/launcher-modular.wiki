**To enable Launcher Modular to start automatically when the device is started:**

**Open the terminal, and type the following commands followed by "enter**

**sudo mount -o rw,remount /**

**cd /home/phablet/.config/ **
**mkdir systemd cd systemd**
**mkdir user**

****sudo nano home/phablet/.config/systemd/user/launcher-modular.service****

# Type or copy the following text

**[Unit]**
**Description=Launcher Modular**
**After=graphical-session.target**

**[Service]**
**ExecStart=/usr/bin/lomiri-app-launch launchermodular.ubuntouchfr_launchermodular**
**Restart=on-failure**

**[Install]**
**WantedBy=graphical-session.target**

**#Save the file and type:**

**systemctl --user daemon-reload**
**systemctl enable --user launcher-modular.service**
**reboot**
