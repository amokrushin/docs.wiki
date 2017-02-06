https://github.com/vuejs-templates/webpack/blob/master/template/test/e2e/nightwatch.conf.js

### npm modules

* [nightwatch](https://github.com/nightwatchjs/nightwatch)
* [selenium-server](https://github.com/eugeneware/selenium-server)
* [node-chromedriver](https://github.com/giggio/node-chromedriver)
* [selenium-webdriver](https://github.com/SeleniumHQ/selenium/tree/master/javascript/node/selenium-webdriver)

# Selenium

* [drivers](https://github.com/SeleniumHQ/selenium/tree/master/javascript/node/selenium-webdriver#installation)
* [configuring the nodes by json](https://github.com/SeleniumHQ/selenium/wiki/Grid2#configuring-the-nodes-by-json)


### Selenium grid hub (remote host)

#### Install

```bash
sudo apt-get install openjdk-8-jre-headless
sudo npm install selenium-standalone@latest -g 
sudo selenium-standalone install

sudo adduser selenium
sudo nano /etc/systemd/system/selenium.hub.service
```

```
[Unit]
Description=Selenium Hub
After=syslog.target network.target

[Service]
Type=simple
User=selenium

ExecStart=/usr/lib/node_modules/selenium-standalone/bin/selenium-standalone start -- -role hub
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable selenium.hub.service
sudo systemctl start selenium.hub.service

# view service status
systemctl status selenium.hub.service

# view service stdout
sudo journalctl -u selenium.hub.service -f --no-pager
```

#### with docker

```bash
sudo docker run \
    --name selenium-hub \
    --restart=always \
    --net="host" \
    -d \
    selenium/hub:latest	
```

Links:
* [grid](https://seleniumhq.github.io/docs/grid.html)
* [selenium-standalone](https://github.com/vvo/selenium-standalone)
* [journalctl howto](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)
* [grid console](http://localhost:4444/grid/console)


### Selenium grid node (local, Windows)

#### Directory structure
```
.
└──selenium
   ├──bin
   |  ├──chromedriver.exe
   |  ├──geckodriver.exe
   |  ├──IEDriverServer.exe
   |  └──MicrosoftWebDriver.exe
   ├──nodeconfig.json
   ├──selenium-server-standalone-3.0.1.jar
   └──start.cmd
```

[Download](http://docs.seleniumhq.org/download/) `selenium-server-standalone-3.x.jar` and required browser drivers

#### Sample `nodeconfig.json`
```json
{
  "capabilities": [
    {
      "browserName": "firefox",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "chrome",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "internet explorer",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "MicrosoftEdge",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    }
  ],
  "maxSession": 1,
  "port": 5555,
  "host": "127.0.0.1",
  "hub": "http://localhost:4444",
  "register": true,
  "registerCycle": 5000,
  "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",
  "nodeStatusCheckTimeout": 5000,
  "nodePolling": 5000,
  "role": "node",
  "unregisterIfStillDownAfter": 60000,
  "downPollingLimit": 2,
  "debug": false,
  "servlets": [],
  "withoutServlets": [],
  "custom": {}
}
```

#### Sample `start.cmd` file
```cmd
java ^
-Dwebdriver.chrome.driver=./bin/chromedriver.exe ^
-Dwebdriver.gecko.driver=./bin/geckodriver.exe ^
-Dwebdriver.ie.driver=./bin/IEDriverServer.exe ^
-Dwebdriver.edge.driver=./bin/MicrosoftWebDriver.exe ^
-jar selenium-server-standalone-3.0.1.jar ^
-role node ^
-nodeConfig nodeconfig.json
```

#### Extra Internet Explorer configuration

https://github.com/nightwatchjs/nightwatch/wiki/Internet-Explorer-Setup
https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver#required-configuration

```
reg add "Microsoft\Internet Explorer\Main\FeatureControl\FEATURE_BFCACHE" /t REG_DWORD /v "iexplore.exe" /d 0 /f
reg add "HKLM\Software\Wow6432Node\Microsoft\Internet Explorer\Main\FeatureControl\FEATURE_BFCACHE" /t REG_DWORD /v "iexplore.exe" /d 0 /f
```


#### PuTTY SSH Tunnels

```
Local, 4444 localhost:4444
Remote, 5555 localhost:5555
```

## docker

### host

#### containers

##### hwdsl2/ipsec-vpn-server

```
sudo docker run \
    --name ipsec-vpn-server \
    --env-file ~/vpn.env \
    --restart=always \
    --net="host" \
    -v /lib/modules:/lib/modules:ro \
    -d \
    --privileged \
    hwdsl2/ipsec-vpn-server
```

##### vpn.env

```ini
VPN_IPSEC_PSK=%randomly generated key, template [\w]{20,30}%
VPN_USER=%USERNAME%
VPN_PASSWORD=%randomly generated password, template [\w]{20,30}%
```

##### selenium/hub

```
sudo docker run \
    --name selenium-hub \
    --restart=always \
    -p 4444:4444/tcp \
    -d \
    selenium/hub:latest
```

#### firewall rules

```
sudo ufw allow proto udp from 192.168.24.0/24 to any port 4444
```

### PC

#### Sample `start.cmd` file

replace `vpn-connection-name` with real one

```
set VPN_CONNECTION_NAME=vpn-connection-name
set GRID_HUB_PORT=4444
set GRID_NODE_PORT=5555

FOR /F "tokens=1-2 delims= " %%a in ('netsh int ip show address "%VPN_CONNECTION_NAME%" ^|find "IP"') do set GRID_NODE_IP=%%b
FOR /F "tokens=1-4 delims=." %%a in ("%GRID_NODE_IP%") do set GRID_HUB_IP=%%a.%%b.%%c.1

java ^
-Dwebdriver.chrome.driver=./bin/chromedriver.exe ^
-Dwebdriver.gecko.driver=./bin/geckodriver.exe ^
-Dwebdriver.ie.driver=./bin/IEDriverServer.exe ^
-Dwebdriver.edge.driver=./bin/MicrosoftWebDriver.exe ^
-jar selenium-server-standalone-3.0.1.jar ^
-role node ^
-nodeConfig nodeconfig.json ^
-host %GRID_NODE_IP% ^
-port 5555 ^
-hub http://%GRID_HUB_IP%:4444
```

#### Sample `nodeconfig.json`

```json
{
  "capabilities": [
    {
      "browserName": "firefox",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "chrome",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "internet explorer",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    },
    {
      "browserName": "MicrosoftEdge",
      "maxInstances": 1,
      "seleniumProtocol": "WebDriver"
    }
  ],
  "maxSession": 1,
  "register": true,
  "registerCycle": 5000,
  "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",
  "nodeStatusCheckTimeout": 5000,
  "nodePolling": 5000,
  "role": "node",
  "unregisterIfStillDownAfter": 60000,
  "downPollingLimit": 2,
  "debug": false,
  "servlets": [],
  "withoutServlets": [],
  "custom": {}
}
```

http://192.168.42.1:4444/grid/console