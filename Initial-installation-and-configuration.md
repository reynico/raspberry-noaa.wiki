# Raspberry PI operating system
I'm using [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) as it have full support for Raspberry PI, simple package manager and it's pretty stable

# Automatic install
After `git clone git@github.com:reynico/raspberry-noaa.git`, `./install.sh` will do (almost) everything for you in a single step. Anyways here's some detailed information on what it does


# Manual install

## Required packages and software
- [WXToIMG](https://wxtoimgrestored.xyz/) for ARM
- `sudo apt-get install predict python-setuptools ntp cmake libusb-1.0 git sox at nginx python3-pip`
- `sudo pip3 install numpy`

### Install rtl_sdr
- `sudo vi /etc/modprobe.d/rtlsdr.conf`
Put:
```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```

- clone rlt-sdr git repo:
```
cd /tmp/
git clone https://github.com/osmocom/rtl-sdr.git
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
make
sudo make install
sudo ldconfig
cd /tmp/
sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/
```

### Install WXToIMG
There's a deb package for it
```
cd /tmp/
wget http://www.wxtoimg.com/beta/wxtoimg-armhf-2.11.2-beta.deb
sudo dpkg -i wxtoimg-armhf-2.11.2-beta.deb
```
## Raspberry-noaa configuration
### Clone this repo
```
cd ~
git clone https://github.com/reynico/raspberry-noaa.git
```
Move `.noaa.conf` to your home folder
```
mv raspberry-noaa/.noaa.conf ~/.noaa.conf
```
Set your `NOAA_HOME` and `NOAA_OUTPUT` paths

### Cron the scheduling job
```
cat <(crontab -l) <(echo "1 0 * * * /home/pi/raspberry-noaa/schedule.sh") | crontab -
```

### Set your Twitter credentials
- Go to [Twitter Developer site](http://developer.twitter.com/) and apply for a developer account.
- Set your credentials on `post.py`
```
CONSUMER_KEY = ''
CONSUMER_SECRET = ''
ACCESS_TOKEN_KEY = ''
ACCESS_TOKEN_SECRET = ''
```

### Set Nginx vhost
Copy the [nginx.cfg](https://github.com/reynico/raspberry-noaa/blob/master/nginx.cfg) file to `/etc/nginx/conf.d/` folder. Configure your paths then reload nginx
```
sudo systemctl reload nginx
```