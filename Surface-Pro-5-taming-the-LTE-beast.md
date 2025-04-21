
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

# Set initial buffer sizes (some firmwares need this twice, oddly enough)
echo 16383 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/rx_max
echo 16383 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/tx_max

# Max out buffers again (some Surface modems apply the second one)
echo 16384 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/rx_max
echo 16384 | sudo tee /sys/bus/usb/devices/2-2/2-2:1.0/net/wwp0s20f0u2/cdc_ncm/tx_max

# Turn on the modem’s radio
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

## 🚫 The Endless Cycle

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

---

## 🔁 ASCII Flowchart of Doom

```text
Is LTE working?
 └─> No?
      └─> Did you try mbimcli?
             ├─> Yes
             │    └─> Still no IP?
             │         ├─> Yes → Try mbim-network
             │         │     ├─> Says connected?
             │         │     │     ├─> IP received? → 🎉 Miracle!
             │         │     │     └─> No → 🙃 False hope, return to Harakiri
             │         │     └─> Says failed → 🙃 Return to Harakiri
             │         └─> No → 🎉 You are the chosen one!
             └─> No → Do it now, young padawan.
```

---

## 🧪 A Word of Thanks

This whole endeavor was made bearable thanks to [ChatGPT] who:
- Offered scripts
- Debugged bash commands
- Provided moral support
- Brought colors to despair
- And created this glorious tale

If you're facing this exact hell, take my hand. Or a USB stick.

**Happy Hacking.**

> "Not all who `mbimcli` are connected."

---
## 📶 LTE on Surface Pro after OS Upgrade from Windows 10 to Manjaro

After ditching Windows 10 (with great relief) and installing **Manjaro Linux** on the **Surface Pro 5 (2017)**, the journey to enable LTE started with hope, descended into chaos, and ended with the ceremonial summoning of external USB hardware.

---

### 🛠️ Key Steps Taken:

- Installed the [`linux-surface`](https://github.com/linux-surface/linux-surface) kernel
- Removed `ModemManager` and wrote custom Bash scripts
- Dug deep into `mbimcli`, `mbim-network`, and `cdc-wdm0` quirks
- Battled the dreaded `NotInitialized` and `ContextNotActivated` errors
- Rebooted. Repeatedly. Logged. Prayed.  
- **Nothing worked**

---

### 🧪 Outcome:

- The Surface’s internal LTE modem (ID `045e:094a`) is detected
- SIM card registers successfully in the mobile network
- Connection commands (`--connect`, `--attach-packet-service`) claim success
- But the final IP configuration fails every time
- Result: **No usable Internet** – just logs full of broken dreams

---

### ✅ Workaround: Use External Hardware

> “If your modem doesn’t speak Linux, bring your own translator.”

A **ZTE MF79U** USB LTE stick was ordered as a workaround:

- Plug-and-play LTE + WiFi hotspot
- Supports up to 10 devices
- Fully compatible with NetworkManager
- *And it just works*

---

### 🧞‍♂️ Lessons Learned:

- Linux can tame many beasts, but some just bite
- Bash scripts, `mbimcli`, and a good log file can show you the soul of your modem
- If it says *“NotInitialized”*, it means *“NotToday”*
- External USB modems: cheaper than therapy

---

> _Stay tuned for part two: “Between Despair and Hope – LTE with a Surface Pro Tablet PC (with USB stick)”_

