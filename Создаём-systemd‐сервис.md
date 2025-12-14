sudo nano /etc/systemd/system/reaction-game.service


[Unit]
Description=Reaction Table Game
After=network.target systemd-user-sessions.service
Wants=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/game/gamepi
ExecStart=/usr/bin/python3 /home/game/gamepi/6.py
Restart=always
RestartSec=2

# framebuffer + SDL
Environment=DISPLAY=:0
Environment=SDL_VIDEODRIVER=fbcon
Environment=SDL_FBDEV=/dev/fb0
Environment=SDL_NOMOUSE=1

[Install]
WantedBy=multi-user.target
