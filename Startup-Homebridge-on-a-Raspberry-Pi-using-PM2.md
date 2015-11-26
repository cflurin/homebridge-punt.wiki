There are many ways to start Homebridge (a node application) automatically when you turn on your Raspberry Pi. PM2 (Process Manager 2) is a quite easy solution.

### Install PM2

```sh
sudo npm install pm2 -g
```

### Start Homebridge:

```sh
cd homebridge
mp2 start app.js
```

### Listing:

```sh
pm2 list
````

### To have more details:

```sh
pm2 show app
```

### Registering Homebridge to run at startup:

**RPi running Jessie**

```sh
sudo pm2 startup systemd -u pi
```

```sh
pm2 dump
```

### Test:

```sh
sudo shutdown -r now
```

### Logs:

```sh
pm2 logs
```

## References

[PM2](https://github.com/Unitech/pm2)