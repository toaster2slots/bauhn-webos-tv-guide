# Pairing a Bauhn webOS TV with a Mac

## Key finding — webOS 25 pairing

The project documents its [compatibility manifest](https://github.com/chros73/bscpylgtv/tree/master/docs/manifests) for **webOS 26 and later**. We also got it working on **webOS 25** with the PIN shown on the TV. No operating system upgrade was needed.

**Tested on a Bauhn ATV50QLEDW-0826 running webOS 25.** The combination that worked was the upstream `bscpylgtv` compatibility manifest **and** PIN pairing. The TV displayed a PIN, the Mac returned `com.webos.app.home`, and a second request returned the correct model without another PIN.

The [RGBW screen test](#run-the-rgbw-screen-test) also works independently. If you just want to check the panel, skip pairing and open the test page in the TV browser.

## What we tested

| Item | Observed on 16 December 2026 |
| --- | --- |
| Television | Bauhn ATV50QLEDW-0826, 50-inch QLED |
| TV platform | webOS 25, build 10.1.8-58 |
| Software version | 33.18.15 |
| Computer | Intel Mac, Python 3.12, Bash |
| Python packages | bscpylgtv 0.5.5, websockets 17.4, sqlitedict 2.1.0 |
| Confirmed | PIN pairing, reuse of pairing, current app, system information, browser colour test |
| Unverified | Other models, Bluetooth control, hardware self-tests, service menus and picture adjustments |

This is an independent report from one TV. Use it only on a TV you own or have permission to control. Keep the remote handy. The TV owner must approve pairing locally. These steps require no firmware changes.

## 1. Check the network

Switch on the TV. Find its IPv4 address in network settings. Connect the Mac and TV to the same trusted home network. In our test the Mac was originally on a different subnet. Once both devices were on the same subnet the TV answered all five pings.

Open Terminal and enter the following. Replace the example address with the TV's actual address. Keep using this Terminal window.

```bash
TV=192.168.0.50
ping -c 5 "$TV"
```

Ping tests reachability only. Some networks block ping or isolate guests. Check the address again after changing Wi-Fi networks.

On this TV the remote menu was **Settings → All Settings → General → Devices → External Devices → TV On With Mobile**. Both Wi-Fi and Bluetooth wake were enabled during the successful test. We did not isolate whether either setting was required. The connection itself used Wi-Fi.

## 2. Install the client and get the compatibility file

With Python 3 installed, run these commands from your home directory. The client uses the working directory for its pairing database by default. Keep that database outside any Git repository.

```bash
cd "$HOME"
python3 -m venv "$HOME/tv-control"
source "$HOME/tv-control/bin/activate"
python -m pip install 'bscpylgtv==0.5.5'
curl -fL https://raw.githubusercontent.com/chros73/bscpylgtv/master/docs/manifests/manifest-comp.json -o "$HOME/tv-control/manifest-comp.json"
python -m json.tool "$HOME/tv-control/manifest-comp.json"
```

Stop if the download or JSON check fails. The upstream file can change. Review the permissions before pairing. Ours requested app, input, power and display controls among others. A permission request does not establish which functions the TV grants.

## 3. Pair using the PIN shown on the TV

Return to the Home screen. With the remote nearby, run the following in the same window.

```bash
bscpylgtvcommand -m "$HOME/tv-control/manifest-comp.json" -t PIN "$TV" get_current_app
```

When prompted, type the fresh PIN displayed by your TV into Terminal and press Return promptly. Treat the PIN as private, even if Terminal echoes it. On the Home screen we received this reply.

```text
com.webos.app.home
```

Another app ID is fine if you have a different app open. Confirm the connection with a second read-only query.

```bash
bscpylgtvcommand -m "$HOME/tv-control/manifest-comp.json" -t PIN "$TV" get_system_info true
```

Our reply included `modelName` equal to `ATV50QLEDW-0826`, `receiverType` equal to `DVB` and `returnValue` equal to `true`. It also contained the serial number. Redact that before sharing. This query identifies the TV. It does not test panel health.

For a new Terminal session, return to your home directory, reactivate the environment and set TV again.

```bash
cd "$HOME"
source "$HOME/tv-control/bin/activate"
TV=192.168.0.50
```

Use the current TV address in place of the example. Keep PINs, serial numbers, pairing keys, the local `.aiopylgtv.sqlite` database and raw logs private.

## Troubleshooting from this TV

| Observation | What helped |
| --- | --- |
| Connection timed out before pairing | Check the TV's current address and both network connections. |
| `403 Pairing rejected: blacklisted certificate detected` | The default registration was rejected. The project's compatibility manifest with TV-approved PIN pairing worked on this unit. Changing pairing type alone failed. |
| Compatibility file alone gave no visible prompt | Use both the manifest and PIN options in step 3. |
| `client did not respond to ping` after entering the PIN | Retry with the new on-screen PIN and enter it promptly. That worked on the next attempt. |
| `KeyboardInterrupt` after Ctrl+C | Terminal stopped the attempt. This alone says nothing about the TV's decision. |
| Repeated failure or no PIN | Stop and check support for your exact model. The browser test below works without pairing. |

## Run the RGBW screen test

Download this repository using **Code → Download ZIP**, extract it and open Terminal in the extracted folder containing README.md and the test folder. The page can also be copied separately. It has no external dependencies.

Find the Mac's active Wi-Fi address in Network settings. Replace the example Mac address below. The Mac and TV need different addresses.

```bash
MAC_IP=192.168.0.20
python3 -m http.server 8080 --bind "$MAC_IP" --directory ./test
```

Leave this command running in the foreground. Serve only the test folder on a trusted network. In the TV web browser open `http://192.168.0.20:8080/`, using your Mac's address. A GET request from the TV in Terminal confirms it fetched the page. A successful request from the Mac alone proves only that the server responds locally.

**Optional remote launch.** If paired, use a separate Terminal window in the same directory used for pairing. Substitute both addresses. Browser launch behaviour can vary, so use manual entry if the browser times out.

```bash
cd "$HOME"
TV=192.168.0.50
"$HOME/tv-control/bin/bscpylgtvcommand" -m "$HOME/tv-control/manifest-comp.json" -t PIN "$TV" launch_app_with_params com.webos.app.browser '{"target":"http://192.168.0.20:8080/"}'
```

The page cycles through red, green, blue, white and black for ten seconds each. Select the picture to request full screen if the browser supports it. Black is intentional. Red returns after ten seconds.

**To stop**, press Home on the remote to leave the picture, then close the browser tab to end the loop. Press Ctrl+C in the server window. Stopping the server alone will not stop an already loaded page. If port 8080 is in use, check for an existing server before starting another.

### What the test showed

On the test unit, vertical lines appeared immediately from cold, stayed in the same positions on red, green, blue and white, and were visible in the TV menus. White appeared pink. No lines were visible on black. This reproduced the fault without an HDMI source. The test cannot identify whether the cause is a driver, a panel bond, the timing controller or a cable. It is a visual check, not a repair. Record the colours and positions for support if you see a similar fault.

## Project references

- [bscpylgtv source and documentation](https://github.com/chros73/bscpylgtv)
- [Compatibility manifest notes](https://github.com/chros73/bscpylgtv/tree/master/docs/manifests) — documented upstream for webOS 26 and later. This report records a successful pairing on one webOS 25 Bauhn.
- [Python package 0.5.5](https://pypi.org/project/bscpylgtv/0.5.5/)

No affiliation with Bauhn, LG or the maintainers of bscpylgtv.
