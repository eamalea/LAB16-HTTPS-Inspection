# LAB 16 — HTTPS Inspection & SSL Pinning Bypass

## ⚠️ Ethical Warning

**This lab should only be applied within a legal framework** (devices/apps you own or authorized audit). SSL pinning bypass is used to analyze the network security of an application, not to compromise production systems.

---

## 📋 Lab Objectives

- Install and use **Objection** (Frida wrapper) to disable SSL pinning on an Android app
- Set up a proxy (Burp Suite or mitmproxy) and install a CA certificate on the device
- Launch the app with Objection and effectively execute `android sslpinning disable` (spawn or attach mode)
- Validate HTTPS traffic capture in clear text and troubleshoot common issues

---

## 📦 Prerequisites

- **PC Setup**: Windows (PowerShell) or macOS/Linux with Python 3.8+ and pip
- **Android Tools**: ADB (Android Platform Tools) - [Download](https://developer.android.com/tools/releases/platform-tools)
- **Frida**: Matching versions on PC and Android device
- **Device**: Android 8+ with USB Debugging enabled
- **Proxy**: Burp Suite or mitmproxy on the PC

### Quick Verification

```powershell
python --version
pip --version
adb version
```

---

## 🔧 Step 1 — Install Objection & Frida on PC

### Option A: Isolated Installation (Recommended)

```powershell
pip install --user pipx
pipx ensurepath
pipx install objection
```

### Option B: Classic Pip Installation

```powershell
pip install --upgrade objection frida frida-tools
```

### Verify Installation

```powershell
objection --version
frida --version
python -c "import frida; print(frida.__version__)"
```

**Note for Windows**: If `objection` is not recognized, add Python's Scripts folder to PATH:
```
%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts
```

---

## 📱 Step 2 — Prepare Device & Start Frida-Server

### Enable USB Debugging & Connect Device

```powershell
adb devices  # Accept the fingerprint on device
```

### Identify CPU Architecture

```powershell
adb shell getprop ro.product.cpu.abi
```

### Download & Push Frida-Server

1. Download matching version from [Frida Releases](https://github.com/frida/frida/releases)
2. Extract `frida-server-<version>-android-<arch>.xz`
3. Push to device:

```powershell
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

### Optional: Forward Ports

```powershell
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### Verify Frida Connection

```powershell
frida-ps -Uai
```

**⚠️ Critical**: Frida version on PC must **exactly match** the frida-server version on device.

---

## 🔐 Step 3 — Configure Proxy & Install CA Certificate

### Launch Proxy

- Start **Burp Suite** or **mitmproxy** on PC
- Note the address/port (e.g., `192.168.X.Y:8080`)

### Configure Device Proxy

On your Android device, go to Wi-Fi settings → Configure proxy to point to the PC address/port

### Install CA Certificate

**For Burp Suite:**
- Visit `http://burp` from the device browser
- Download and install the certificate

**For mitmproxy:**
- Visit `http://mitm.it` → Android → Install

### Important Notes

- SSL pinning bypass doesn't replace CA validation; the app will accept any certificate "validated" by a permissive TrustManager
- Install the CA certificate for proper MITM without app errors
- If the app ignores user CAs (restrictive Network Security Config), Objection's patch handles it by neutralizing OkHttp/TrustManager verification

### Quick Validation

Open browser on device and visit an HTTPS site. The proxy should capture the requests.

---

## 🚀 Step 4 — Launch App with Objection & Disable SSL Pinning

### Identify Target Package

```powershell
frida-ps -Uai | Select-String -Pattern "https|ssl|okhttp"  # PowerShell (optional)
```

### Strategy 1: Spawn (Recommended if app does early pinning)

```powershell
objection -g com.example.app explore --startup-command "android sslpinning disable"
```

### Strategy 2: Attach (Use if spawn crashes)

```powershell
# First, open the app normally on device
objection -g com.example.app explore
# Then in the Objection console:
android sslpinning disable
```

### Expected Output

- Console confirms SSL pinning hooks installed
- App no longer shows certificate errors
- Proxy displays HTTPS requests (URLs, headers, sometimes body)

### Useful Objection Commands

```
help android sslpinning
android hooking search classes pin
android hooking search classes trust
```

---

## ✅ Step 5 — Validation

### Generate Traffic

Use app features (login, API requests, navigation) to generate HTTPS traffic

### Verify in Proxy

- ✓ HTTPS requests from app appear
- ✓ Responses visible without SSL alerts in app
- ✓ Hooks triggered in Objection console

### Deliverables (if assignment)

- [ ] Output of `objection --version` and `frida --version`
- [ ] Output of `frida-ps -Uai`
- [ ] Exact launch command used
- [ ] Proxy capture showing HTTPS traffic from app

---

## 🐛 Troubleshooting (FAQ)

### "Unable to connect to remote frida-server"

```powershell
adb devices                    # Verify device status
adb shell ps | grep frida     # Check if frida-server running
# Align versions: frida PC = frida-server Android
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### Objection crashes on spawn or app crashes

- Try **attach mode** instead (open app manually, then inject)
- Disable other startup commands; inject only `android sslpinning disable`

### Proxy captures nothing

- Verify Wi-Fi proxy settings (correct IP/port, same network as PC)
- Check CA certificate is installed (no warnings on HTTPS sites)
- Some apps bypass proxy (direct sockets, Cronet) → try VPN MITM or require root

### App uses Cronet or native SSL pinning

- Objection targets Java layers (OkHttp/TrustManager)
- For 100% native pinning (BoringSSL/OpenSSL), use native Frida scripts
- Check with: `android hooking search classes okhttp` and `conscrypt`

### App still fails despite "success" message

- Verify app generates traffic through patched stack
- Reload classes: `android hooking search classes` then retry `android sslpinning disable`
- Check for multiple HTTP clients in app

### Obfuscated/renamed packages

- Use `android hooking search classes pin` and `trust` to find candidates
- Adapt based on Objection's suggestions

---

## 💡 Best Practices

✓ Start with **spawn** mode for early patching; switch to attach if unstable  
✓ One `--startup-command` at a time to isolate issues  
✓ Minimize verbose logging (some apps detect IO patterns)  
✓ Clean up after testing: stop frida-server and remove CA certificate  

---

## 📋 Quick Checklist

- [ ] Objection, Frida, and frida-server installed & versions aligned
- [ ] Proxy running and CA certificate installed on device
- [ ] Objection launched (spawn or attach) with `android sslpinning disable` executed
- [ ] HTTPS traffic from app visible in proxy
- [ ] Blocking points addressed (Cronet/native → native Frida scripts if needed)

---

## 🔗 References

- [Frida Documentation](https://frida.re/)
- [Objection GitHub](https://github.com/sensepost/objection)
- [Burp Suite Certificate](https://support.portswigger.net/customer/portal/articles/1841102-Installing%20Burp's%20CA%20certificate%20in%20Firefox)
- [mitmproxy Installation](https://mitmproxy.org/docs/overview-installation/)

---

**Lab Repository**: [LAB16-HTTPS-Inspection](https://github.com/eamalea/LAB16-HTTPS-Inspection)

*Documentation created for educational and authorized security testing purposes only.*
