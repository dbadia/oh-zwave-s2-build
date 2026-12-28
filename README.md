# OpenHAB Z-Wave Binding with S2 Support

## S2 Overview

Security 2 (S2) splits a Z-Wave network into three security classes. Each class has its own AES-128 network key, so a compromised key only exposes its own class. During inclusion, an ECDH key exchange (Curve25519) securely hands the class keys to the joining node.

### Security classes

| Class | Intended for | Inclusion check |
|---|---|---|
| S2 Access Control | Door locks and garage door openers (most trusted) | DSK verified (PIN or QR scan) |
| S2 Authenticated | Normal household devices: sensors, dimmers, sirens, thermostats | DSK verified (PIN or QR scan) |
| S2 Unauthenticated | Constrained controllers that can't authenticate a joining node | None. Encrypted, but the device's identity isn't proven |

* Legacy S0 is a separate class. It is used by older devices that don't support S2.  The zwave bindings prior to this one support S0 only.

## Authenticated inclusion

Door locks and garage door openers **require** authenticated inclusion. The user must verify the device's DSK (Device Specific Key) by entering its PIN or scanning its QR code. Locks can't be included in the Unauthenticated class.

The PIN is the first 5 digits of the DSK. On the device label or box, it is underlined next to the QR code:

<img src="docs/images/zwave-qr-pin.webp" alt="Z-Wave QR code with the PIN underlined" width="200">

### Current limitation: no UI for PIN entry

The binding has no UI for PIN entry yet. Until one exists, enter PINs manually in a file (see below)

## Installation

1. Ensure your current OH install is 5.3.0 or higher.  If not, it is suggested that you upgrade before proceeding.  You are welcome to test with older openhab versions, but I won't be making fixes for anything prior to 5.3.0
1. Uninstall your old zwave binding.  The procedure to do this varies according to which it was installed.  Doing this will not erase your exsiting zwave things as those are stored on the zwave stick itself.
1. After uninstalling the old zwave jar, clean the contents of the cache and tmp directories  `userdata/cache/*` and `userdata/tmp/*`
2. Download the latest .jar from [releases](releases/)

3. Copy the jar into your openHAB addons directory
    (package installs use `/usr/share/openhab/addons/`, manual installs use `$OPENHAB_ROOT/addons/`)

4. Use the karaf console and ensure that the 5.4.0.xxx version is the ONLY zwave binding:

        openhab> bundle:list | grep -i zwave
        325 x Active   x  80 x 5.4.0.202612271712      x openHAB Add-ons :: Bundles :: ZWave Binding
   if mulitple entries exist, the old version **must** be removed before proceeding.  ChatGPT or your favorite LLM can guide you through the process.

5. ensure zwave DEBUG is enabled.  This is critical for troubleshooting
6. restart your openhab server


## Testing
1. check your logs for any zwave related errors that were not there previously
2. test a few of your existing devices to ensure they still work (especially S0 door locks if you have them)
3. Pair a zwave plus device.  If the device is already paired, you will need to exclude, then re-include it.  You cannot "upgrade" devices to S2
4. In order to test unauthenticated S2, start inclusion via the normal process and check your logs for SECURITY_2_INC events.  Successful inclusion will have a "SECURITY_2 << COMMANDS_SUPPORTED_REPORT" log entry.  Example below
5. In order to test authenticated S2, add the device pin to `userdata/tmp/zwave-s2-dsk.txt`  then follow the normal process for inclusion.  The pin will be removed from that file once inclusion completes.  You do not need to restart after adding the pin
6. Report successes/failures/grievences to this thread https://community.openhab.org/t/z-wave-s2-security-work/52060

Thank you for testing!

## Example successful inclusion log 

    tail -n 4000 zwave.log | grep -e "<< " -e ">> " -e "FAILED"

    2026-12-27 13:28:37.889 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << KEX_REPORT echo=false csa=false, supportedkexSchemes=[KEX Scheme 1 _1] supportedEcdhProfiles=[Curve25519] requestedKeys=[S2_ACCESS_CONTROL, S0]
    2026-12-27 13:28:37.892 [2.748] [DEBUG] [alization.ZWaveNodeInitStageAdvancer] - NODE 33: SECURITY_2_INC << KEX_REPORT csa=false, kexSchemes=[KEX Scheme 1 _1], ecdhProfiles=[Curve25519], keyTypes=[S2_ACCESS_CONTROL, S0]
    2026-12-27 13:28:37.894 [2.748] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> KEX_SET echoFlag=false kexSetData=csa=false, kexSchemes=[KEX Scheme 1 _1], ecdhProfiles=[Curve25519], keyTypes=[S2_ACCESS_CONTROL]
    2026-12-27 13:28:37.949 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << PUBLIC_KEY_REPORT includingNode=false deviceEcdhPublicKeyBytesLength=32
    2026-12-27 13:28:37.954 [2.748] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> PUBLIC_KEY_REPORT includingNode=true ourPublicKeyBytesLength=32
    2026-12-27 13:28:38.738 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << NONCE_GET sequenceNumber=176
    2026-12-27 13:28:38.739 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> NONCE_REPORT sequenceNumber=34, spanOutOfSync=true  mpanOutOfSync=false includesRei=true
    2026-12-27 13:28:38.804 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << KEX_SET echo=true csa=false, supportedkexSchemes=[KEX Scheme 1 _1] supportedEcdhProfiles=[Curve25519] requestedKeys=[S2_ACCESS_CONTROL]
    2026-12-27 13:28:38.805 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> KEX_REPORT echoFlag=true, kexReportData=csa=false, kexSchemes=[KEX Scheme 1 _1], ecdhProfiles=[Curve25519], keyTypes=[S2_ACCESS_CONTROL, S0]
    2026-12-27 13:28:38.863 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << NETWORK_KEY_GET requestedKeysList=[S2_ACCESS_CONTROL]
    2026-12-27 13:28:38.863 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> NETWORK_KEY_REPORT keyType=S2_ACCESS_CONTROL keybytes.len=16
    2026-12-27 13:28:38.920 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << NONCE_GET sequenceNumber=179
    2026-12-27 13:28:38.921 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> NONCE_REPORT sequenceNumber=37, spanOutOfSync=true  mpanOutOfSync=false includesRei=true
    2026-12-27 13:28:38.987 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> TRANSFER_END keyVerified=true
    2026-12-27 13:28:38.987 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> NONCE_GET sequenceNumber=38
    2026-12-27 13:28:39.037 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << NONCE_REPORT sequenceNumber=181 spanOutOfSync=true mpanOutOfSync=false includesNonce=true
    2026-12-27 13:28:39.112 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << TRANSFER_END keyRequestComplete=true keyVerified=false
    2026-12-27 13:28:39.115 [er-20] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC >> NONCE_GET sequenceNumber=40
    2026-12-27 13:28:40.394 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2_INC << NONCE_REPORT sequenceNumber=183 spanOutOfSync=true mpanOutOfSync=false includesNonce=true
    2026-12-27 13:28:40.471 [hread] [DEBUG] [ndclass.impl.CommandClassSecurity2V1] - NODE 33: SECURITY_2 << COMMANDS_SUPPORTED_REPORT commandClasses=[0x63, 0x8B, 0x4E, 0x71, 0x87, 0x4C, 0x62, 0x70, 0x80, 0x5D, 0x7A, 0x86, 0x73, 0x72, 0x5A, 0x8E, 0x59, 0x85]
