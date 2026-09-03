# eSIM on the Surface 

Supported Surface devices with LTE modems have two logical SIM slots:

- Slot 0 is the physical nano-SIM tray
- Slot 1 is the built-in eSIM (soldered eUICC)


## Requirements

- `mbimcli` (from `libmbim`) for talking MBIM to `/dev/cdc-wdm0`. We'll use its "Microsoft UICC Low Level Access" subservice.
- `lpac`, a Local Profile Assistant.
- `ModemManager` for general modem management operations and registering on the network.

In order to find out which slot is for nano sim and which one is eSIM use `ms-query-slot-info` is 0-indexed so you run it twice. Do mind that nearly all operations on `/dev/cdc-wdm0` require root:`

```
# mbimcli -d /dev/cdc-wdm0 -p --ms-query-slot-info-status=0
[/dev/cdc-wdm0] Slot info status retrieved:
	        Slot '0': 'state-active'

# mbimcli -d /dev/cdc-wdm0 -p --ms-query-slot-info-status=1
[/dev/cdc-wdm0] Slot info status retrieved:
	        Slot '1': 'state-active-esim-no-profiles'

```


Now we have to point lpac at the correct SIM slot and correct MBIM backend which are picked with a few environment variables.

```
LPAC_APDU=mbim
LPAC_APDU_MBIM_DEVICE=/dev/cdc-wdm0
LPAC_APDU_MBIM_UIM_SLOT=2          # 1-based! slot "2" here == mbimcli's slot 1 (the eSIM)
LPAC_APDU_MBIM_USE_PROXY=true      # share the device 
```

Do note that lpac's env var is
1-indexed, so in this case
`LPAC_APDU_MBIM_UIM_SLOT=1` (the default) means mbimcli slot 0 (physical SIM),
and `=2` means mbimcli slot 1 (the eSIM) in this case.

`LPAC_APDU_MBIM_USE_PROXY=true` is used since `mbim-proxy` is spawned by ModemManager, and without it lpac would just time out waiting for  exclusive access to `/dev/cdc-wdm0` to execute the transaction.

## Terminal Capability

As a sanity test to make sure the eUICC is present, powered and working, we ask the modem to give us the ATR (Answer To Reset) information from its current power cycle which is just a handshake a smartcard sends after initializing containing low level info.

```
# mbimcli -d /dev/cdc-wdm0 -p --ms-query-uicc-atr

Succesfully retrieved ATR info:
	response: [...]

```


At this stage, the eUICC will most likely refuse to let you SELECT the ISD-R (remote provisioning) applet with errors like `operation failed: SelectFailed`. Presumably, this is due per SGP.22 which specifies that an eUICC is allowed to refuse ISDR selection unless the terminal has first declared, via the "TERMINAL CAPABILITY" command, that it supports eUICC/LPA. lpac's pcsc backend should send this automatically,  but if it doesn't you can just send it manually:

```
# mbimcli -d /dev/cdc-wdm0 -p \
  --ms-set-uicc-terminal-capability="terminal-capability=A9088100820101830107"
```

The byte string `A9 08 81 00 82 01 01 83 01 07` is fixed. It's the TLV wrapping the sub-tags the spec requires to declare LPA support. In which tag A9 is terminal capability.

If sending the TC command seems stuck or the MBIM transaction times out, it might be beneficial to switch to another slot and back and try again. 

```
# mbimcli -d /dev/cdc-wdm0 -p --ms-set-device-slot-mappings=0   # bounce off
sleep 1
# mbimcli -d /dev/cdc-wdm0 -p --ms-set-device-slot-mappings=1   # onto the eSIM
sleep 1
# mbimcli -d /dev/cdc-wdm0 -p \
  --ms-set-uicc-terminal-capability="terminal-capability=A9088100820101830107"
```

After that, opening the ISD-R channel should work fine:

```
sudo env LPAC_APDU=mbim LPAC_APDU_MBIM_DEVICE=/dev/cdc-wdm0 \
  LPAC_APDU_MBIM_UIM_SLOT=2 LPAC_APDU_MBIM_USE_PROXY=true \
  lpac chip info
  
{"type":"lpa","payload":{"code":0,"message":"success","data":{"eidValue":"...","EuiccConfiguredAddresses":{"defaultDpAdd
ress":null,"rootDsAddress":"lpa.ds.gsma.com"},"EUICCInfo2":{"profileVersion":"2.1.0","svn":"2.2.0","euiccFirmwareVer":"3.1.0","e
xtCardResource":{...},"uiccCapability":[...],"rspCapability":[...],"euiccCiPKIdListForVerification":[...],"euiccCiPKIdListForSig
ning":[...],...},"rulesAuthorisationTable":[...]}}}
```


## Activate your eSIM

You can activate your eSIM with a standard LPA activation string (probably embedded in the QR code provided by your carrier), in the usual `LPA:1$<SM-DP+ host>$<matching ID>` form. Download the profile with lpac, and make sure you have env vars as before. It's best to have an stable internet connection for this step:

```
sudo env LPAC_APDU=mbim LPAC_APDU_MBIM_DEVICE=/dev/cdc-wdm0 \
  LPAC_APDU_MBIM_UIM_SLOT=2 LPAC_APDU_MBIM_USE_PROXY=true \
  lpac profile download -a 'LPA:1$...$...'
```

lpac should now walk through the whole SGP.22 handshake and finish with the new profile's ICCID. 
```
{"type":"progress","payload":{"code":0,"message":"es10b_get_euicc_challenge_and_info","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es9p_initiate_authentication","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es10b_authenticate_server","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es9p_authenticate_client","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es8p_metadata_parse","data":{"iccid":"...","serviceProviderName":"SamanTel","profileName":"8998...9183","iconType":null,"icon":null,"profileClass":null}}}
{"type":"progress","payload":{"code":0,"message":"es10b_prepare_download","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es9p_get_bound_profile_package","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"progress","payload":{"code":0,"message":"es10b_load_bound_profile_package","data":"SM-V4-072-BB-GTM.PR.GO-ESIM.COM"}}
{"type":"lpa","payload":{"code":0,"message":"success","data":{"seqNumber":0,"iccid":"...","bppCommandId":"unknown","errorReason":"unknown"}}}
```


Take note of the `data.profileName` field in the es8p_metadata_parse message which is going to be your profile name. The freshly installed profile should now appear when running `lpac profile list` with appropriate env vars. It's probably disabled though. Enable it:

```
# LPAC_APDU=mbim LPAC_APDU_MBIM_DEVICE=/dev/cdc-wdm0 \
  LPAC_APDU_MBIM_UIM_SLOT=2 LPAC_APDU_MBIM_USE_PROXY=true \
  lpac profile enable 8998...9183 
```

Your provider probably wants to know about the successful install. Notify them via the notification queue on the eUICC:

```
# LPAC_APDU=mbim LPAC_APDU_MBIM_DEVICE=/dev/cdc-wdm0 \
  LPAC_APDU_MBIM_UIM_SLOT=2 LPAC_APDU_MBIM_USE_PROXY=true \
  lpac notification process 0 -r 
```

At this point it's good to once again switch the slots back and forth.

```
# mbimcli -d /dev/cdc-wdm0 -p --ms-set-device-slot-mappings=0
sleep 2
# mbimcli -d /dev/cdc-wdm0 -p --ms-set-device-slot-mappings=1
sleep 2
# mbimcli -d /dev/cdc-wdm0 -p --query-subscriber-ready-status

[/dev/cdc-wdm0] Subscriber ready status retrieved:
	      Ready state: 'initialized'
	    Subscriber ID: '.....'
	        SIM ICCID: '8998...9183'
	       Ready info: 'none'
	Telephone numbers: (0) 'unknown'

```


Enable the modem:

```
mmcli -L                 # note the current modem index
sudo mmcli -m <N> -e     # enable the modem
mmcli -m <N>
```

Expected result:

```
...
Status | state: registered
       | access tech: lte
3GPP   | operator name: SamanTel
       | registration: home
       | packet service state: attached
SIM    | slot 2: .../SIM/7 (active)
...
```

Proceed to set up a new Broadband connection with the correct APN in NetworkManager if you wish now.

Tested devices:
- Surface Pro 7 Plus Model Number 1961