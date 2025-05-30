# 🧠 Wake-on-LAN Configuration

While I’m working on automating this feature, manual setup is currently required.

## ✅ What You’ll Need
- Machine with wake on LAN enabled and LLM set to autostart.
  - [How to enable wake on LAN](enable-your-device)
  - [Autostarting Ollama](Autostarting-Ollama)
- Local IP address of the client (The device running the LLM Chat app — e.g., your phone or tablet) 
  - Example: 192.168.1.42
  - Referred to as bind address, defaults to 0.0.0.0 if unspecified and sometimes works.
- MAC address of the host machine (The server running Ollama) 
  - Example: 00:1A:2B:3C:4D:5E
- Broadcast address for your network 
  - Usually your subnet’s highest address — e.g., 192.168.1.255 for 192.168.1.0/24

## 📲 Finding Your Local IP Address

### On iPhone / iPad
	1.	Open the Settings app.
	2.	Tap Wi-Fi.
	3.	Tap the ⓘ (Info) icon next to your connected network.
	4.	Your IP Address is listed under IPv4 Address.

### On macOS (MacBook / Mac)
	1.	Open System Settings → Network.
	2.	Select your active network (Wi-Fi or Ethernet).
	3.	Your IP Address will be listed on the right.


## 🖥️ Finding Your MAC Address (Host running Ollama)

### On macOS
	1.	Go to System Settings → Network.
	2.	Select your current network and click Details (or Advanced).
	3.	Navigate to the Hardware tab — your MAC Address will be listed.

Or, use Terminal: `ifconfig | grep ether`

### On Linux

Open a terminal and run: `ip link show`

Look for "ether" next to your active interface (e.g., eth0, wlan0).

### On Windows
	1.	Press Win + R, type cmd, and press Enter.
	2.	Run: `ipconfig /all`
	3.	Find your active adapter. The Physical Address is your MAC.

