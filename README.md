# Ath10kMac

[English](#english) 

## English

### Overview

Hello! This has been committed back to the main branch of Ath10kMac, but has been superceded by [NOTNlCE/AirportQCA](https://github.com/NOTNlCE/AirportQCA/tree/qca9377-wifi) in functionality, and therefore has been archived. At the time of archive, 12/2/26, native WiFi and Bluetooth are working on the Killer 1435 chip on my XPS 9380. Please see updated repos for information.

Ath10kMac is an experimental macOS kernel extension for Qualcomm Atheros Wi-Fi adapters on Intel x86_64 Macs and Hackintosh systems. It is a community fork of [jonasw8/Ath10kMac](https://github.com/jonasw8/Ath10kMac).

This fork documents and extends support for the QCA9377 found in one Dell Inspiron 15-3567. The driver is experimental. A successful build only means that the code compiled; it does not prove that Wi-Fi will work on a different adapter revision, laptop, macOS release, or router.

There is currently no prebuilt release package or installer. Build from source and test with a spare USB EFI before changing a working internal EFI.

### Work in this fork

- Added a QCA9377 board-data profile selected by the adapter's PCI IDs: vendor/device **168c:0042**, subsystem **1028:1810**. The firmware preparation step includes the corresponding board data in the driver payload.
- Extended the WPA2-Personal security path to handle AES/CCMP pairwise encryption with either AES/CCMP or TKIP group keys. This allows the tested mixed WPA2 configuration where the access point advertises both TKIP and CCMP pairwise suites and uses a TKIP group key. TKIP pairwise encryption is still unsupported.
- Added and expanded regression coverage for QCA9377 identification, WPA2 security-suite parsing, key installation/rekey handling, and security diagnostics.
- Fixed CE-ring DMA mapping to walk all `IODMACommand` segments and accept a ring only when they cover the full buffer contiguously within the adapter's 32-bit DMA address range. Added diagnostics for ring allocation failures. This addresses a 4 KiB segment result for a 64 KiB ring observed during recovery on the test system.
- Improved the Ath10k Connectivity companion app: menu-bar connection states, animated connecting indicator, optional Keychain password storage, preferred saved-network reconnect, Launch at Login, and a copyable access-point security report that does not include the Wi-Fi password.

### Important: Adding support for another QCA9377 board

The kext already matches the QCA9377 PCI ID `168c:0042`. That match only attaches the driver; it does not guarantee that the adapter has a matching board-data payload. Ath10kMac reads the chip revision after reset to choose a supported hardware candidate, then selects an embedded payload by exact PCI subsystem IDs and chip revision.

The current QCA9377 payload is allowlisted for subsystem `1028:1810` (the tested Dell adapter), chip revision `1` (`hw1.1`), and target `0x05020001`. Another laptop can use the same QCA9377 PCI ID but require different board calibration. A PCI match alone does not mean that board is supported.

To add another QCA9377 board:

1. Keep the existing Dell profile. Use the new adapter's actual subsystem IDs and verified board data for that exact board from the appropriate Qualcomm/Linux firmware set.
2. Extend `scripts/prepare-firmware.py` to validate and package that board data as a separate profile. Do not hand-edit the generated `src/kext/Ath10kPayload.hpp`.
3. Register the profile for the exact PCI device, subsystem vendor/device, chip revision, and compatible firmware target. Add profile-selection coverage in `tests/test_qca9377_flow.cpp`. If the silicon revision or firmware target differs, add the matching hardware candidate and verified firmware/OTP payload as needed.
4. Do not spoof the subsystem IDs or reuse Dell calibration blindly. Keep the first test on a backed-up USB EFI and verify driver startup and Wi-Fi before claiming support.

### Hardware and software validation

The QCA9377 work in this fork was tested on:

| Item | Tested configuration |
| --- | --- |
| Laptop | Dell Inspiron 15-3567 |
| Wi-Fi adapter | Qualcomm Atheros QCA9377 |
| PCI vendor/device | 168c:0042 |
| PCI subsystem | 1028:1810 |
| Operating system | macOS Sequoia 15.6, build 24G84, x86_64 |
| Driver | Ath10kMac 0.0.98; loaded and CE-ring allocation succeeded in a follow-up run |
| Build tools | Xcode 16.4 |

On that configuration, network scanning, connection, and internet traffic were confirmed on the tested 2.4 GHz and 5 GHz networks. A WPA2-Personal mixed-cipher network using CCMP/AES pairwise and TKIP group encryption connected successfully.

A follow-up v0.0.98 run reported active power and successful CE-ring allocation, and Wi-Fi connected after a delay. Repeated startup and sleep/wake validation is still needed; the stage responsible for the delay has not been isolated.

These are results from one adapter, one laptop, and the networks tested. They are not a compatibility guarantee or a controlled throughput benchmark. The QCA6174 support and performance figures mentioned in the upstream project have not been independently revalidated as part of this QCA9377 work.

### How the driver and app work

Ath10kMac handles the adapter and Wi-Fi connection. macOS sees the resulting connection through an Ethernet-style network interface; the driver does not add the normal macOS Wi-Fi controls for this adapter.

Use **Ath10k Connectivity** to scan, choose a network, enter its password, connect, and view connection status. Keep the app running while connected. If enabled, the app stores the password in the macOS Keychain and tries saved networks in preferred order when it starts. Its menu-bar menu can be set to launch the app at login. Launch at Login uses macOS 13 or later.

After sleep, the app can reinitialize the adapter and reconnect. The Wi-Fi association is not maintained during sleep (WoWLAN is not implemented).

### Wi-Fi security support

| Network/security mode | Status |
| --- | --- |
| Open network | Supported |
| WPA2-Personal / PSK | Supported with AES/CCMP pairwise encryption and AES/CCMP or TKIP group encryption |
| Mixed WPA2 advertisement | Supported when the adapter can select CCMP pairwise; TKIP group encryption was tested |
| WPA3-Personal / SAE | Not supported |
| Required Protected Management Frames (PMF / 802.11w) | Not supported |
| TKIP pairwise encryption | Not supported |
| WPA/WPA2 Enterprise / EAP | Not supported |
| DFS channels | Not supported |
| Access point/host mode, AirDrop, and AWDL | Not supported |

Security support is intentionally limited. A router that requires WPA3, PMF, TKIP pairwise, or enterprise authentication will not connect. Optional PMF behavior has not been broadly tested.

### Known limitations and reported behavior

- QCA9377 support has been verified only on the PCI subsystem and laptop listed above. Other QCA9377 revisions need testing.
- Automatic reconnect after startup can be delayed on the tested system. It has sometimes stayed at “Reconnecting” or “Negotiating” before completing. Reconnection is best-effort; keep the app open and use Scan/Retry if it does not finish.
- Verbose/debug boot on the test system displayed repeated low-level Ath10kMac diagnostics and appeared to pause during startup. The boot-time impact and cause have not been measured or isolated. Reports should include whether verbose or Ath10k debug boot arguments were enabled.
- Sleep recovery restarts the adapter and reconnects; it does not preserve the previous Wi-Fi session. The v0.0.98 DMA-ring path succeeded in one follow-up run, but repeated wake tests are still needed.
- The kext is experimental and can cause a kernel panic or prevent startup if a device or configuration is incompatible.

### Build from source

Build on an Intel Mac with macOS, Xcode and its command-line tools, Python 3, and the repository's MacKernelSDK submodule.

Clone the repository and initialize its submodules:

```sh
git clone --recurse-submodules https://github.com/thekunalthakur/Ath10kMac.git
cd Ath10kMac
```

If you already cloned without submodules, run:

```sh
git submodule update --init --recursive
```

Build the kext and the companion app:

```sh
make clean
make kext
make app
```

The firmware preparation and kext symbol check run as part of the build. Outputs:

- Kext: `build/out/Ath10kMac.kext`
- App: `build/Ath10k Connectivity.app`

The project build targets Intel x86_64. QCA9377 runtime validation documented above was on Sequoia 15.6. Building successfully does not validate the firmware, OpenCore setup, or Wi-Fi behavior on another system.

### Test with OpenCore

**Do not replace a working internal EFI for the first test.** Keep a recoverable backup and boot from a separate USB EFI first.

1. Build the kext and copy `build/out/Ath10kMac.kext` into the USB EFI at `EFI/OC/Kexts/`.
2. In OpenCore's `Kernel -> Add`, add an entry for `Ath10kMac.kext` with:
   - Arch: `x86_64`
   - BundlePath: `Ath10kMac.kext`
   - ExecutablePath: `Contents/MacOS/Ath10kMac`
   - PlistPath: `Contents/Info.plist`
   - Enabled: `True`
3. Validate `config.plist` with the tools matching your OpenCore version and boot using the USB's OpenCore entry.
4. Confirm that the kext loads, scan and connect with Ath10k Connectivity, and verify actual traffic before considering any internal-EFI change.

OpenCore configurations differ by system. Preserve the existing kext order and other required kexts; this README does not provide a universal EFI or config.plist.

### Report a test or issue

Reports from other machines—especially QCA9377 systems—are welcome. Include:

- Laptop and adapter model, adapter revision if known, PCI vendor/device and subsystem IDs.
- macOS version/build, Ath10kMac version, and Ath10k Connectivity version.
- Wi-Fi band, channel, and security mode (for example, WPA2-PSK with CCMP pairwise and TKIP group).
- What happened, what you expected, and steps to reproduce it.
- Whether the problem occurs at boot, scan, authentication/negotiation, traffic, disconnect, or wake.
- For boot/reconnect delays, whether verbose or debug boot arguments were enabled.

To collect diagnostics from the project directory:

```sh
sudo sh scripts/test-runtime.sh > ~/Desktop/ath10k-runtime.txt
```

The script samples Ath10kMac runtime state, reads recent kernel logs, and records network-interface/DHCP details. It writes the report to the Desktop; it does not upload it. Review and redact SSIDs, BSSIDs, MAC addresses, IP addresses, serial numbers, and any other private details before attaching it. Do not include Wi-Fi passwords or an unredacted EFI/config.plist.

### License

The Ath10kMac project code in this repository is released under the **GNU General Public License v3.0 (GPL-3.0)**. See the repository-root [LICENSE](LICENSE). Third-party files and bundled assets can have separate terms.

The QCA9377 firmware is distributed under separate Qualcomm Atheros terms and includes additional notices. Review [the firmware license](firmware/LICENSE.QualcommAtheros_ath10k), [the firmware notices](firmware/QCA9377/hw1.0/notice_ath10k_firmware-6.txt), and [the provenance record](firmware/QCA9377/hw1.0/PROVENANCE.json) before redistributing firmware. The prepared firmware payload is derived from those files; the root GPL license does not replace their terms.

MacKernelSDK is included as a Git submodule and retains the license provided by its upstream project. See [Acidanthera/MacKernelSDK](https://github.com/acidanthera/MacKernelSDK) for its terms.

### Credits

This fork builds on [jonasw8/Ath10kMac](https://github.com/jonasw8/Ath10kMac) and the wider community work already credited in the project. See the source files and firmware directory for component licenses, provenance, and detailed acknowledgments.
