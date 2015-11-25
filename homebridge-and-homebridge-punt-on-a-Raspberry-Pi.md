Homebridge-punt is a Plugin for the [homebridge](https://github.com/nfarina/homebridge) NodeJS server that emulates the iOS HomeKit API.

If you are new to Raspberry Pi / Raspbian, please first read the documentation [here](https://www.raspberrypi.org/documentation/linux/).

## Basic setup

Log in as pi [ **not root!** ]

Unsure?

```sh 
whoami
```

```sh
sudo apt-get update
sudo apt-get upgrade
```
How do I know which version I'm running?

```sh
uname -a
```
Wheezy or Jessie?

```sh
lsb_release -a
```

## Install Node

Check gcc version (4.8 is required)

```sh
gcc --version
gcc (Raspbian 4.8.2-21~rpi3rpi1) 4.8.2
```

Install gcc 4.8 if necessary

```sh
sudo apt-get install gcc-4.8 g++-4.8

sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 20
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 20
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
````

Reboot the Raspberry Pi.

**Raspberry Pi 2 Model B**

Via sources
```sh
wget https://nodejs.org/dist/v4.2.1/node-v4.2.1-linux-armv7l.tar.gz 
tar -xvf node-v4.2.1-linux-armv7l.tar.gz 
cd node-v4.2.1-linux-armv7l
sudo cp -R * /usr/local/
```

or [via package manager as root from official repo](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
```sh
sudo apt-get install curl
sudo curl --silent --location https://deb.nodesource.com/setup_4.x | bash -
sudo apt-get install --yes nodejs
```

**Raspberry Pi Model B, B+**

```sh
wget https://nodejs.org/dist/v4.2.1/node-v4.2.1-linux-armv6l.tar.gz 
tar -xvf node-v4.2.1-linux-armv6l.tar.gz 
cd node-v4.2.1-linux-armv6l
sudo cp -R * /usr/local/
```

To check Node.js is properly install and you have the right version, run the command:

```sh
node -v
```

## Install Avahi

This is required by the `mdns` package in `HAP-NodeJS` library.

```sh
sudo apt-get install libavahi-compat-libdnssd-dev
```

## Install homebridge

```sh
npm install -g homebridge
```

## Install homebridge-punt

```sh
npm install -g homebridge-punt
```

You may have to use `sudo` depending on your system.

### Configuration

Add the punt-platform in config.json in your home directory inside `.homebridge`.

```sh
{
  "bridge": {
    "name": "Homebridge",
    "username": "CC:22:3D:E3:CE:30",
    "port": 51826,
    "pin": "031-45-154"
  },
  
  "platforms": [
    {
      "platform" : "punt",
      "name" : "punt"
    }
  ],           

  "accessories": []
}
```

Add `config-punt.json` into your directory `.homebridge/plugins/homebridge-punt`.

```sh
{
  "gateway": {
    "name": "fhem",
    "url": "127.0.0.1",
    "port": "8083",
    "auth": {"user": "foo", "password": "bar"},
    "run": true,
    "longpoll": true
  },
    
  "simulator": {
    "run": true,
    "port": "4080"
  },
  
  "monitor": {
    "run": true,
    "port": "8081"
  },
  
  "accessories": [
    {
      "name": "alarm_control",
      "service": "Switch"
    },
    {
      "name": "temp_control",
      "service": "Switch"
    },
    {
      "name": "flex_lamp",
      "service": "Outlet"
    },
    {
      "name": "garden_door",
      "service": "ContactSensor"
    },
    {
      "name": "local_weather",
      "service": "TemperatureSensor"
    },
    {
      "name": "led_bulb",
      "service": "Lightbulb"
    },
    {
      "name": "bathroom_blind",
      "service": "WindowCovering",
      "operationmode": "venetian"
    }
  ]
}
```

### Test Homebridge

Set `simulator mode` in the config-punt.json, in order to test the installation without connecting to the fhem-server.

```sh
  "gateway": {
    "name": "fhem",
    "url": "127.0.0.1",
    "port": "8083",
    "auth": {"user": "foo", "password": "bar"},
    "run": false,
    "longpoll": true
  },
```

start homebridge

```sh
homebridge
```

stop homebridge

```sh
ctrl+c
```

**Use Homebridge**

Define ```config-punt.json``` for your Application.

Validate your config-punt.json [here](http://jsonlint.com/)


## Updates

**Node/npm Update**

```sh
sudo npm cache clean -f
sudo npm install -g n
sudo n latest

```

```sh
sudo npm install npm -g
````

**Hombridge Update**

```js
cd homebridge
git reset --hard
git pull
```

The package.json is also updated, therefore remove the unneeded dependencies again.

```sh
npm update
```

## Troubleshooting

**FAQ 1: I got ERR installing homebridge**

**Tip 1:** Try to reduce the dependencies to a minimum and run

```sh
npm cache clean
npm install
```
again.

**FAQ 2: The Homekit app (e.g. EVE) doesn't find Homebridge.**

**Tip 2:** Install avahi-utlis

```sh
sudo apt-get install avahi-utils
```

run
```sh
avahi-browse -t _http._tcp
+  wlan0 IPv6 Homebridge       _hap._tcp         local
+  wlan0 IPv4 Homebridge       _hap._tcp         local
```
Homebridge not displayed? There might be an issue with your LAN/WLAN Layout.
Try a simple Layout without Switches/Repeaters.
A Wifi-Dongle instead of the Ethernet cable might help.

**Tip 3:** Install _Discovery - Bonjour Browser_ on your iOS device.

Run Discovery and see if HAP (_hap._tcp) shows up.

Not found? See Tip 2 LAN/WLAN Layout.

**Tip 4:** Change config.json

```javascript
    "bridge": {
        "name": "Homebridge",
        "username": "CC:22:3D:E3:CE:30",
        "port": 51826,
        "pin": "031-45-154"
    },
```
to another name and username

```javascript
    "bridge": {
        "name": "Homebridge-02",
        "username": "CC:22:3D:E3:CE:31",
        "port": 51826,
        "pin": "031-45-154"
    },
```

and run homebridge again.

EVE will find the new Homebridge-02.

**FAQ 3: Server error: Error: listen EADDRINUSE**

**Tip 5:** Change the port number in config.json

```javascript
    "bridge": {
        "name": "Homebridge",
        "username": "CC:22:3D:E3:CE:30",
        "port": 51926,
        "pin": "031-45-154"
    },
```

No solution found? Open a new issue with the specifications about your RPi:

```sh
uname -a
gcc --version
```
```sh
package.json
```
```sh
ERR! messages
...
```

## References

* [HomeBridge](https://github.com/nfarina/homebridge)
* [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS)
* [blog.wia.io](http://blog.wia.io/installing-node-js-v4-0-0-on-a-raspberry-pi/)
* [node-arm](http://node-arm.herokuapp.com/)
* [nodejs.org](https://nodejs.org/en/)
* [npm](https://www.npmjs.com/)
* [Raspberry Pi](https://www.raspberrypi.org/)
* HomeKit:
* [Siri commands](http://www.apple.com/ios/siri/)