TODO by Rosta:
mid:1
mtype:raw/basic
stype:dpa
dpa:{
req:00.00.06.03.FF.FF,
timeout:0
}
By mohlo být následovně - minimalistické:
1)
mid:1
mtype:dpa-raw
dpa-raw:{
req:00.00.06.03.FF.FF,
timeout:0
}
mid:1
mtype:dpa-raw
mstatus:ok
dpa-raw:{
req:xxxx,
cnf:xxxx,
rsp:xxxx,
timeout:0,
timestamp:0
}
2)
mid:2
mtype:dpa-extended
dpa-extended:{
address: 1,
device/peripheral:thermometer,
command: read,
hwpid:ffff,
timeout:0
}
mid:2
mtype:dpa-extended
mstatus:ok
dpa-extended:{
address: 1,
device/peripheral:thermometer,
command: read,
hwpid:ffff,
parsed-rsp-value1:
parsed-rsp-value2:
…
timeout:0,
timestamp:0
}
3)
mid:3
mtype:config
config:{
mode: operational,
timestamp:true
}
mid:3
mtype:config
mstatus:ok
Pak je otázka, jak rozlišíme write-read operace. Doposud to byly write operace.
Pokud budu chtít si pouze vyčíst v jakém nastavení je daemon.
Možná pro read:
REQ READ
mid:3
mtype:config
config:{
}
RESPONSE READ
mid:3
mtype:config
mstatus:ok
config:{
mode: operational,
timestamp:true
}
…
Pokračování:
Co jsem koukal na ten UDP protokol, tak jsem našel tyto struktury
Status
device info
-type
-host name
-mac address
-id
-release version and date
tr module info
-type
-mid
-os
-dpa
-status
system/daemon status
-daemon status
-daemon error
-power
-date/time
Nevím jak moc řešit device info, ale tr module info a daemon status asi ano.
Přes JSON bych měl mít možnost si vyčíst tyto informace.
A pak přes UDP je možné realizovat následující:
UDP protocol cmds
-get gw identification
-get gw status
-write data to tr module
0x50 Write OK
0x60 Write Error (number of data = 0 or more than TR buffer COM length)
0x61 Write Error (SPI bus busy)
0x62 Write Error (IQRF - CRCM Error)
-read tr module info
-reset gw
-reset tr module
-send data to tr module
-send gw status message
Možná:
REQ READ
mid:4
mtype:status
status:{
}
RESPONSE READ
mid:4
mtype:status
mstatus:ok
status:{
daemon:{
version:
release:
mode:
channels:
interface:
…
}
tr-module:{
type:
mid:
os:
dpa:
status:
}
}
Také nesmíme zapomenout na upload:
REQ WRITE
mid:5
mtype:upload
status:{
file:…
}
mid:5
mtype:upload
mstatus:ok