### IMPORTANT

**The latest homebridge Version uses homebridge Plugins. This `Homebridge Installation` works only with the old Version.**

In order to optimize the time-consuming installation on a Raspberry Pi we can remove all unneeded dependencies. If you are new to Raspberry Pi / Raspbian, please first read the documentation [here](https://www.raspberrypi.org/documentation/linux/).

**Tested with Wheezy and Jessie.**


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

## Download Homebridge

```sh
git clone https://github.com/nfarina/homebridge.git
cd homebridge
```

## Install Homebridge

Remove all dependencies you don't need in package.json:

```js
"ad2usb": "git+https://github.com/alistairg/node-ad2usb.git#local",
"carwingsjs": "0.0.x",
"chokidar": "^1.0.5",
"eibd": "^0.3.1",
"elkington": "kevinohara80/elkington",
"harmonyhubjs-client": "^1.1.4",
"harmonyhubjs-discover": "git+https://github.com/swissmanu/harmonyhubjs-discover.git",
"lifx-api": "^1.0.1",
"lifx": "git+https://github.com/magicmonkey/lifxjs.git",
"node-hue-api": "^1.0.5",
"node-icontrol": "^0.1.4",
"node-milight-promise": "0.0.x",
"tough-cookie": "^2.0.0",
"sonos": "0.8.x",
"telldus-live": "0.2.x",
"teslams": "1.0.1",
"unofficial-nest-api": "git+https://github.com/hachidorii/unofficial_nodejs_nest.git#d8d48edc952b049ff6320ef99afa7b2f04cdee98",
"wemo": "0.2.x",
"wink-js": "0.0.5",
"komponist" : "0.1.0",
"yamaha-nodejs": "0.4.x",
```

**Note:** node 4.x.x only works removing at least

```sh
"harmonyhubjs-client": "^1.1.4",
"harmonyhubjs-discover": "git+https://github.com/swissmanu/harmonyhubjs-discover.git",
```
**Update 2015-10-16:**
Homebridge uses the new **hap-nodejs npm module**, thus the minimalist package.json looks like:

```javascript
{
  "name": "homebridge",
  "description": "HomeKit support for the impatient",
  "version": "0.1.1",
  "scripts": {
    "start": "DEBUG=* node app.js || true"
  },
  "repository": {
    "type": "git",
    "url": "git://github.com/nfarina/homebridge.git"
  },
  "license": "ISC",
  "dependencies": {
    "color": "0.10.x",
    "hap-nodejs": "^0.0.2",
    "mdns": "^2.2.4",
    "node-persist": "0.0.x",
    "q": "1.4.x",
    "request": "2.49.x",
    "xml2js": "0.4.x",
    "xmldoc": "0.1.x",
    "debug": "^2.2.0"
  }
}
```

**Install**

```sh
npm install
```

The installation - depending on your package.json - should end with messages like:
```sh
debug@2.2.0 node_modules/debug
└── ms@0.7.1

node-persist@0.0.6 node_modules/node-persist
├── q@1.1.2
└── mkdirp@0.3.5

color@0.10.1 node_modules/color
├── color-convert@0.5.3
└── color-string@0.3.0 (color-name@1.0.1)

xmldoc@0.1.4 node_modules/xmldoc
└── sax@0.6.1

request@2.49.0 node_modules/request
├── aws-sign2@0.5.0
├── forever-agent@0.5.2
├── caseless@0.8.0
├── tunnel-agent@0.4.1
├── oauth-sign@0.5.0
├── stringstream@0.0.4
├── json-stringify-safe@5.0.1
├── mime-types@1.0.2
├── qs@2.3.3
├── node-uuid@1.4.3
├── form-data@0.1.4 (mime@1.2.11, async@0.9.2)
├── combined-stream@0.0.7 (delayed-stream@0.0.5)
├── http-signature@0.10.1 (assert-plus@0.1.5, ctype@0.5.3, asn1@0.1.11)
├── bl@0.9.4 (readable-stream@1.0.33)
└── hawk@1.1.1 (cryptiles@0.2.2, boom@0.4.2, sntp@0.2.4, hoek@0.9.1)

xml2js@0.4.12 node_modules/xml2js
├── sax@1.1.3
└── xmlbuilder@3.1.0 (lodash@3.10.1)

mdns@2.2.10 node_modules/mdns
├── bindings@1.2.1
└── nan@2.0.9

HAP-NodeJS@0.0.1 node_modules/HAP-NodeJS
├── node-persist@0.0.3 (q@1.1.2, mkdirp@0.3.5)
├── curve25519@1.1.0 (bindings@1.2.1, nan@2.0.9)
├── srp@0.2.0 (bignum@0.11.0)
└── ed25519@0.0.3 (bindings@1.2.1, nan@2.0.9)
```

**>>> If you get ERR, goto Troubleshooting before you continue.**

Ready?

**Test Homebridge**

Download "config-fake.json" to the homebridge folder and "FakeOutlet.js" to the accessories folder.
Rename config-fake.json to config.json.

start homebridge

```sh
npm run start
```

stop homebridge

```sh
ctrl+c
```

**Use Homebridge**

Define ```config.json``` for your Application.

Validate your config.json [here](http://jsonlint.com/)

```sh
npm run start
```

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