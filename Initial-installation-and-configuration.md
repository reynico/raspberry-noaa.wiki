# Raspberry PI operating system
I'm using [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) as it have full support for Raspberry PI, simple package manager and it's pretty stable

# Required packages and software
- [WXToIMG](https://wxtoimgrestored.xyz/) for ARM
- `sudo apt-get install predict python-setuptools ntp cmake libusb-1.0 git sox at nginx`

## Install rtl_sdr
- `sudo vim /etc/modprobe.d/rtlsdr.conf`
Put:
```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```
- clone rlt-sdr git repo:
```
cd /tmp/
git clone https://github.com/keenerd/rtl-sdr.git
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON
make
sudo make install
sudo ldconfig
cd /tmp/
sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/
```

## Install WXToIMG
There's a deb package for it
```
cd /tmp/
wget https://wxtoimgrestored.xyz/beta/wxtoimg-linux-armhf-2.11.2-beta.tar.gz
sudo cp -r etc/* /etc/
sudo cp -r usr/* /usr/
```
# Raspberry-noaa configuration
## Clone this repo
```
cd ~
git@github.com:reynico/raspberry-noaa.git
```
Move `.noaa.conf` to your home folder
```
mv raspberry-noaa/.noaa.conf ~/.noaa.conf
```
Set your `NOAA_HOME` and `NOAA_OUTPUT` paths

## Cron the scheduling job
```
cat <(crontab -l) <(echo "1 0 * * * /home/pi/raspberry-noaa/schedule.sh") | crontab -
```

## Set your Twitter credentials
- Go to [Twitter Developer site](http://developer.twitter.com/) and apply for a developer account.
- Set your credentials on `post.py`
```
CONSUMER_KEY = ''
CONSUMER_SECRET = ''
ACCESS_TOKEN_KEY = ''
ACCESS_TOKEN_SECRET = ''
```

## Set Nginx vhost
Copy the [nginx.cfg](https://github.com/reynico/raspberry-noaa/blob/master/nginx.cfg) file to `/etc/nginx/conf.d/` folder. Configure your paths then reload nginx
```
sudo systemctl reload nginx
```