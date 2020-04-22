<img src="https://camo.githubusercontent.com/057efe39855e1a06d6c7f264c4545fc435954717/68747470733a2f2f692e696d6775722e636f6d2f585337396654432e706e67"/>

# MEETHING NODE
Meething is designed as a browser-only application. 
* Regular users should only install/run a simple node with  `webrtc-gun`.
* Service Operators should install/run all the supernode elements.

### Node Ingredients
* [x] Gun Meething

### SuperNode Ingredients
* [x] Gun Meething
* [x] Gun Multisocket Server
* [x] CoTurn Server
* [ ] Medooze SFU

---------------

<img src=https://user-images.githubusercontent.com/1423657/79577881-b6ae2480-80c5-11ea-925c-8d69c2168613.png width=100 />

### TURN/STUN Server
We will install and configure `coturn` as STUN/TURN server for our stack

#### Installation
```
sudo apt install coturn
```
##### Enable Service
```
sudo sed -i '/TURNSERVER_ENABLED/c\TURNSERVER_ENABLED=1' /etc/default/coturn
```

#### Generate Certificate
The TURNS application mandates usage of valid SSL/TLS certificates. Let's use letsencrypt for that:
```
certbot-auto certonly --standalone --rsa-key-size 4096 -m admin@stun.domain.com -d stun.domain.com
```

#### Configure Coturn
```
listening-port=3478
tls-listening-port=5349
alt-listening-port=0
alt-tls-listening-port=0
#listening-ip=10.20.30.40
#external-ip=10.20.30.40
min-port=49152
max-port=65535
lt-cred-mech
user=meething:meething
realm=stun.domain.com
user-quota=100
stale-nonce=600
cert=/etc/letsencrypt/live/stun.domain.com/fullchain.pem
pkey=/etc/letsencrypt/live/stun.domain.com/privkey.pem
cipher-list="ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384"
syslog
no-loopback-peers
no-multicast-peers
mobility
no-cli
no-tlsv1
no-tlsv1_1
no-sslv3
```

#### Test STUN/TURN
Test your server using [Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/)
```
stun:stun.domain.com
turn:stun.domain.com
```
##### Output Example
The tool should return both `srflx` and `relay` candidates
```
Time 	Component 	Type 	Foundation 	Protocol 	Address 	Port 	Priority
0.005	1	host	0	udp	f64e6390-6340-45ef-a734-550c936a906e.local	60409	126 | 32512 | 255
0.006	1	host	4	tcp	f64e6390-6340-45ef-a734-550c936a906e.local	9	125 | 32704 | 255
0.006	2	host	0	udp	f64e6390-6340-45ef-a734-550c936a906e.local	60410	126 | 32512 | 254
0.006	2	host	4	tcp	f64e6390-6340-45ef-a734-550c936a906e.local	9	125 | 32704 | 254
0.048	1	srflx	1	udp	xx.xx.xx.xx	60409	100 | 32543 | 255
0.083	1	relay	3	udp	yy.yy.yy.yy	59528	5 | 32542 | 255
0.092	2	srflx	1	udp	xx.xx.xx.xx	60410	100 | 32543 | 254
0.126	2	relay	3	udp	yy.yy.yy.yy	56838	5 | 32542 | 254
0.126	Done
```

---------------

<img src=https://user-images.githubusercontent.com/1423657/79577881-b6ae2480-80c5-11ea-925c-8d69c2168613.png width=100 />

### Gun Multisocket
Gun MultiSocket provides an ephemeral stack of Gun instances for Meething group/room isolation on the fly 

##### Installation
```
cd /usr/src
git clone https://github.com/meething/gundb-multisocket
cd gundb-multisocket
npm install
```
##### Generate Certificate
The application mandates usage of valid SSL/TLS certificates. Let's use letsencrypt for that:
```
certbot-auto certonly --standalone --rsa-key-size 4096 -m admin@meething.domain.com -d meething.domain.com
```

##### Configuration
Edit the desired parameters in `multisocket.config.js`
```
 SSL : true,
 SSLKEY : '/etc/letsencrypt/live/meething.domain.com/privkey.pem',
 SSLCERT  : '/etc/letsencrypt/live/meething.domain.com/fullchain.pem',
 PORT: 8765,
 ```
 
##### Start
```
 pm2 start multisocket.config.js
```
 
##### Testing
The server should be responding at `https://meething.domain.com:8765/gun`
 
---------------

<img src=https://user-images.githubusercontent.com/1423657/79577881-b6ae2480-80c5-11ea-925c-8d69c2168613.png width=100 />

### Gun Meething
Gun Meething sits on top of the stack and provides API/UI and user access to the video conference bridge

##### Installation
```
cd /usr/src
git clone https://github.com/meething/webrtc-gun
cd webrtc-gun
npm install
```
##### Configuration
Edit the desired parameters in `meething.config.js`
```
 SSL : true,
 SSLKEY : '/etc/letsencrypt/live/meething.domain.com/privkey.pem',
 SSLCERT  : '/etc/letsencrypt/live/meething.domain.com/fullchain.pem',
 PORT: 443,
 ```
 
##### Start
```
 pm2 start meething.config.js
```

##### Testing
The server should respond at `https://meething.domain.com`


---------------