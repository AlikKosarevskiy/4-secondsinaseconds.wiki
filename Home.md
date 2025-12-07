Welcome to the 4-secondsinaseconds wiki!
https://yingkeen.com/setting-up-raspberry-pi-with-3-5-inch-touch-screen-xpt2046.html

sudo raspi-config

    Go to Interface Options → SPI → Enable

    Reboot:

    sudo reboot

📦 Step 4: Install Driver

git clone https://github.com/goodtft/LCD-show.git
chmod -R 755 LCD-show
cd LCD-show/
sudo ./LCD35-show

Now HDMI disconnected