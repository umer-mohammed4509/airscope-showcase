# Airscope

**A Wi-Fi analyzer and live connection monitor for macOS**, built by [Umer Mohammed](https://github.com/umer-mohammed4509).

Airscope scans every nearby network, decodes the full contents of each access point's beacons, captures in monitor mode to find hidden networks and connected clients, watches your connection from the menu bar, keeps 14 days of history, and runs speed tests with live gauges.

**The source code is private.** [Request access](https://github.com/umer-mohammed4509/airscope-showcase/issues/new?template=request-access.yml) and I'll send you an invitation.

![Networks list](docs/screenshots/networks.png)

## What it does

### Scan
Finds every Wi-Fi network in range with its real name and BSSID, band, channel, width, signal, noise, SNR, security, PMF, Wi-Fi generation, spatial streams, 802.11k/v/r support, channel utilization and client count. A passive scan switches the Mac's Wi-Fi into monitor mode and hops across 2.4, 5 and 6 GHz to reveal hidden networks and the clients talking to each access point.

### Read the beacons
Click any network to see what its access point advertises, decoded field by field: security suites, HT/VHT/HE/EHT capabilities, BSS Load, roaming support, Wi-Fi 7 multi-link, WMM settings, WPS device info and more, with the raw bytes for every element.

![Beacon details](docs/screenshots/beacon-details.png)

### See the spectrum
Spectrum-style channel plots for each band show how networks overlap, shade DFS channels and suggest the least crowded channels.

![Channel view](docs/screenshots/channel-view.png)

### Monitor live
A menu bar app samples the connection every 2 seconds and charts signal, noise, SNR, transmit rate, MCS and channel utilization, with roams marked. A connection summary flags signal drops, rising noise, weak or repeated roams and busy channels, and internet checks tell a Wi-Fi problem apart from DNS trouble, a captive portal or an outage. Notifications, AP labels, a floating mini monitor (⌃⌥W) and Open at Login are included.

![Live monitor](docs/screenshots/live-monitor.png)

### Look back
Fourteen days of per-minute history on a zoomable timeline shaded by band, with sleep gaps, filterable events and CSV export.

![History](docs/screenshots/history.png)

### Test speed
Download, upload, idle latency and responsiveness with live gauges, a throughput chart and history, plus a note on whether Wi-Fi or the internet connection is the bottleneck.

![Speed test](docs/screenshots/speed-test.png)

## How it's built

- **Swift (single file):** AppKit menu bar app using CoreWLAN, CoreLocation, Network.framework and UserNotifications. Includes a privileged monitor-mode capture helper, a 2-second sampler with event detection, JSON Lines history storage, and a token-protected local web server on 127.0.0.1.
- **Dashboard (single HTML file):** plain JavaScript with no frameworks. Parses CSV, pcap and pcapng with radiotap headers, decodes 802.11 information elements, and draws every chart as hand-built SVG. Light and dark themes.
- **Distribution:** one self-contained shell script that compiles and installs the app on any Mac with Apple's Command Line Tools.

Requires macOS 13 or later.

## Get access

The code is shared by invitation. [Open an access request](https://github.com/umer-mohammed4509/airscope-showcase/issues/new?template=request-access.yml) with your GitHub username and what you'd like to do with it.

---

© 2026 Umer Mohammed. Screenshots show sample data.
