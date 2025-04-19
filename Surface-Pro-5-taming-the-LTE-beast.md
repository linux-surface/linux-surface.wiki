# How I Tried to Tame the Surface LTE Modem under Linux (And Ended Up Buying a USB Stick)

*An epic journey of bash, rage, and ritual LTE sacrifices.*

---

## ✨ The Setup

- **Device**: Microsoft Surface Pro (2017)
- **OS**: Manjaro Linux (Cinnamon Desktop)
- **Kernel**: linux-surface (6.13.6)
- **Modem**: Microsoft Surface LTE/GPS (ID 045e:094a)
- **SIM**: MedionMobile (E-Plus/APN: `internet.eplus.de`)

---

## ⚡ The Goal

Use the built-in LTE modem *without* ModemManager.  
Why? Because ModemManager couldn’t even detect the modem. So I decided to go full bash-samurai and do it myself.

---

## 🔌 Step 1: Waking the Beast

```bash
#!/bin/bash
# /usr/local/bin/lte_modem_fix.sh

# Set cdc_ncm buffer sizes for stability
echo 16383 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/rx_max
echo 16383 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/tx_max

echo 16384 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/rx_max
echo 16384 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/tx_max


# Turn on the modem
mbimcli -d /dev/cdc-wdm0 --set-radio-state=on
```

Without this script, the modem won't even *think* about cooperating.

---

## 🧙‍♂️ Step 2: DIY Connection Script

```bash
#!/bin/bash
# /usr/local/bin/lte_connect_direct.sh

DEVICE="/dev/cdc-wdm0"
APN="internet.eplus.de"

/usr/local/bin/lte_modem_fix.sh
sleep 2

mbimcli -d $DEVICE --query-subscriber-ready-status
sleep 1

mbimcli -d $DEVICE --register-automatic
sleep 2

mbimcli -d $DEVICE --attach-packet-service
sleep 2

mbimcli -d $DEVICE --connect="access-string=$APN,auth=none" --no-close
sleep 2

IP_INFO=$(mbimcli -d $DEVICE --query-ip-configuration)
IP=$(echo "$IP_INFO" | grep "IP \[0\]:" | awk '{print $3}')
GW=$(echo "$IP_INFO" | grep "Gateway:" | awk '{print $2}')

if [[ -n "$IP" && -n "$GW" ]]; then
    ip link set wwp0s20f0u2 up
    ip addr flush dev wwp0s20f0u2
    ip addr add "$IP" dev wwp0s20f0u2
    ip route add default via "$GW" dev wwp0s20f0u2
    echo "[OK] LTE is active."
else
    echo "[FAIL] No IP/Gateway received."
fi
```

Spoiler: It didn't work. `NotInitialized` and `ContextNotActivated` errors haunted me.

---

## 🌀 A Messy Flowchart

Just to illustrate the madness:

+---------------------+
| Power on Modem     |
| (radio ON)         |
+---------+-----------+
          |
          v
+---------------------+
| SIM Ready?          |
+---------+-----------+
          |
          v
+---------------------+
| Network Registration|
| (state: home)       |
+---------+-----------+
          |
          v
+---------------------+
| Attach Packet Service
| (often: NotInitialized)
+---------+-----------+
          |
          v
+---------------------+
| Try Direct Connect  |
| via mbimcli         |
| (often: fails)      |
+---------+-----------+
          |
          v
+---------------------+
| Try mbim-network    |
| (says: Connected)   |
| BUT no IP config    |
+---------+-----------+
          |
          v
+---------------------+
| Retry everything.   |
| Sacrifice coffee.   |
+---------+-----------+
          |
          v
+---------------------+
| Final decision:     |
| Buy USB LTE stick   |
+---------------------+


---

## 🔁 The Endless Cycle

No matter what:
- Radio: ON
- SIM: OK
- Registered: home
- Packet service: fails with `NotInitialized`
- IP config: always ends in `ContextNotActivated`

Even using `mbim-network` with a valid `/etc/mbim-network.conf`...

```ini
APN=internet.eplus.de
APN_USER=
APN_PASS=
PROXY=yes
```

...led to false hope:

> "Network started successfully"

...but `ip a` and `ip route` say:

> *"lol nope"*

---

## 💩 Final Form: Harakiri Script

When you give up but still want closure:

```bash
#!/bin/bash
# /usr/local/bin/lte_harakiri.sh

DEVICE="/dev/cdc-wdm0"
APN="internet.eplus.de"

function step() { echo -e "\e[34m[STEP]\e[0m $1"; }
function info() { echo -e "\e[36m[INFO]\e[0m $1"; }
function fail() { echo -e "\e[31m[FAIL]\e[0m $1"; }
function check() { echo -e "\e[33m[CHECK]\e[0m $1"; }
function done() { echo -e "\e[32m[FERTIG]\e[0m $1"; }

info "Starte LTE-Harakiri-Ritual für $DEVICE..."
step "Setze Puffergrößen..."
echo 16384 | sudo tee /sys/class/net/wwp0s20f0u2/cdc_ncm/rx_max

echo 16384 | sudo tee /sys/class/net/wwp0s20f0u2/cdc_ncm/tx_max

step "Aktiviere Funkmodul..."
mbimcli -d $DEVICE --set-radio-state=on

check "SIM-Status:"
mbimcli -d $DEVICE --query-subscriber-ready-status --no-close

check "Registriere im Mobilfunknetz..."
mbimcli -d $DEVICE --register-automatic
sleep 2
mbimcli -d $DEVICE --query-registration-state

info "Starte Packet Service..."
if ! mbimcli -d $DEVICE --attach-packet-service; then
    fail "attach-packet-service gescheitert"
fi

info "Versuche Verbindung mit APN '$APN' aufzubauen..."
mbimcli -d $DEVICE --connect="access-string=$APN,ip-type=ipv4,auth=none" --no-close || fail "Verbindung gescheitert"

check "IP-Konfiguration:"
mbimcli -d $DEVICE --query-ip-configuration || fail "Keine IP erhalten. Opfer wurde abgelehnt."

done "LTE Harakiri abgeschlossen. Ergebnis ungewiss."
```

It did nothing, except make me laugh. And that was *needed*.

---

## 🚪 The Final Straw

We ordered a **Huawei E3372h-320 USB LTE stick**.

Because sometimes the smartest thing you can do is:  
> *"Turn off the Surface modem and turn on your sanity."*

---

## 🧪 A Word of Thanks

This whole endeavor was made bearable thanks to [ChatGPT], who:
- Offered scripts
- Debugged bash commands
- Provided moral support
- Brought colors to despair
- Drew a flowchart and added levity
- Helped publish this glorious tale

If you're facing this exact hell, take my hand. Or a USB stick.

**Happy Hacking.**

> "Not all who `mbimcli` are connected."

---

*PS: If this helped you or made you laugh while sobbing, star the repo and pour one out for `cdc-wdm0`. It tried.*

