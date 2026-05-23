# OpenWX <img src="https://cdn.jsdelivr.net/npm/bootstrap-icons/icons/radar.svg" width="24"> SDR - Installation Guide

## Quick Installation on Raspberry Pi

This guide will help you install OpenWXSDR on your Raspberry Pi from a pre-packaged archive.

### Prerequisites

- Raspberry Pi 4 / 5 / 400 / 500 (8GB recommended, 4GB minimum) or x86_64 PC
- Raspberry Pi OS (Debian Trixie or newer)
- RTL-SDR dongle, Airspy R2 oder Airspy Mini
- Antenna suitable for 400-406 MHz
- Internet connection (optional for telemetry upload)
- Approximately 500 MB free disk space

### Step 1: Download OpenWXSDR

Connect to your Raspberry Pi via SSH or open a terminal, then download the latest version:

```bash
cd ~
wget https://github.com/DL2MF/OpenWXSDR/releases/download/openwxsdr/OpenWXSDR-1.0.45.tar.gz
```

**Optional: Verify the download** (recommended)

```bash
# Copy the checksum from GitHub releases page:
echo (sha256:08a69f7b5f071c70ceeb077680a57a00c3e99fd3c221ee4deb1175af858ac337) > SHA256SUMS.txt

# Verify integrity
sha256sum -c SHA256SUMS.txt

# Should show: OpenWXSDR-1.0.45.tar.gz: OK
```

If verification fails, delete the file and download again.

### Step 2: Extract the Archive

```bash
tar -xzf OpenWXSDR-1.0.45.tar.gz
cd OpenWXSDR
```

### Step 3: Run the One-Step-Installer Script

The installation script will:
- Update system packages
- Install all dependencies (RTL-SDR, Python, build tools)
- Download and compile rs1729/RS decoders
- Create Python virtual environment
- Configure RTL-SDR (blacklist DVB-T drivers)
- Test your RTL-SDR connection

```bash
chmod +x install.sh
bash install.sh
```

The One-Step-Installer will guide you to the complete installation process:

<img width="881" height="523" alt="grafik" src="https://github.com/user-attachments/assets/87df8e6a-f127-4308-a686-7e05b317326e" />

<img width="920" height="560" alt="grafik" src="https://github.com/user-attachments/assets/50bc149d-9a5d-4e06-be6d-f1150e1c4170" />


It will install RTL-SDR dependencies, the rs1729 decoders and all required system libraries:

<img width="881" height="559" alt="grafik" src="https://github.com/user-attachments/assets/f4fe5f48-a034-4a01-b552-9d75aa75f50a" />

<img width="871" height="557" alt="grafik" src="https://github.com/user-attachments/assets/f689d2ce-bb80-4970-9e02-46930c1c6638" />

<img width="892" height="552" alt="grafik" src="https://github.com/user-attachments/assets/7de49c6f-9320-497d-9d5a-68ab5878ec00" />


**Note:** The installation will take 5-10 minutes depending on your internet speed and Pi model. You may be prompted for your sudo password.

### Step 4: Configure OpenWXSDR

Edit the configuration file to match your setup:

```bash
nano config.yaml
```

**Minimum required changes:**

1. **Set your location** (for map centering):
   ```yaml
   webui:
     map:
       default_lat: 51.5074    # Replace with your latitude
       default_lon: -0.1278    # Replace with your longitude
   ```

2. **Set your callsign/station ID:**
   ```yaml
   uploader_callsign: 'YOUR_CALLSIGN'  # Your amateur radio call or station ID
   ```

3. **Configure OpenWX server** (if uploading data):
   ```yaml
   output:
     udp:
       enabled: true
       host: 'your.openwx.server'  # Or use 'api0.opnwx.de' for OpenWX network
       port: 55672
   ```

4. **Set frequency ranges for your region:**
   
   Europe:
   ```yaml
   detection:
     freq_ranges:
       - [400150000, 406000000]  # 400.15-406 MHz
   ```
   
   North America:
   ```yaml
   detection:
     freq_ranges:
       - [400150000, 406000000]  # 400-406 MHz
       - [1668000000, 1700000000]  # 1668-1700 MHz (optional)
   ```

Save with `Ctrl+O`, `Enter`, then exit with `Ctrl+X`.

### Step 5: Test the Installation

First, test your RTL-SDR connection:

```bash
python3 openwxsdr.py --test-sdr
```

You should see: `✓ SDR connection successful!`

If you see errors, check the [Troubleshooting](#troubleshooting) section below.

### Step 6: Run OpenWXSDR

Start the application:

```bash
source venv/bin/activate
python3 openwxsdr.py
```

You should see output like:
```
============================================
  OpenWXSDR - Streamlined Radiosonde Decoder Framework
  Version 1.0.45
============================================

2026-04-30 12:34:56 - OpenWXSDR - INFO - Initializing OpenWXSDR...
2026-04-30 12:34:56 - OpenWXSDR - INFO - Initializing RTL-SDR...
2026-04-30 12:34:56 - SpectrumAnalyzer - INFO - RTL-SDR initialized: 402.700 MHz, 2.40 MSPS, gain=40
2026-04-30 12:34:57 - WebUI - INFO - Web UI started at http://0.0.0.0:5000
2026-04-30 12:34:57 - OpenWXSDR - INFO - OpenWXSDR started successfully!
```

**Leave this terminal open** - OpenWXSDR is now running.

### Step 7: Access the Web Interface

Open a web browser and navigate to:

```
http://<your-pi-ip-address>:5000
```

To find your Pi's IP address:
```bash
hostname -I
```

Example: `http://192.168.1.100:5000`

You should see:
- Interactive map with your location
- System status showing "0 Active Sondes" (until radiosondes are detected)
- Real-time updates every 2 seconds

### Step 8: Install as System Service (Recommended)

To run OpenWXSDR automatically on boot and keep it running in the background:

**Stop the manual instance first** (press `Ctrl+C` in the terminal where it's running).

Then install the service:

```bash
sudo bash scripts/install_service.sh
sudo systemctl enable openwxsdr
sudo systemctl start openwxsdr
```

Check the service status:
```bash
sudo systemctl status openwxsdr
```

You should see: `Active: active (running)`

View real-time logs:
```bash
sudo journalctl -u openwxsdr -f
```

**Service Management Commands:**

```bash
# Start the service
sudo systemctl start openwxsdr

# Stop the service
sudo systemctl stop openwxsdr

# Restart the service
sudo systemctl restart openwxsdr

# View status
sudo systemctl status openwxsdr

# View logs
sudo journalctl -u openwxsdr -f

# Disable autostart on boot
sudo systemctl disable openwxsdr
```

---

## Verification

### Check if it's working:

1. **Web Interface:** Open `http://<pi-ip>:5000` in browser
2. **Logs:** Check for signal detections:
   ```bash
   tail -f logs/openwxsdr.log
   ```
3. **Spectrum:** Verify scanning is active:
   ```bash
   tail -f logs/openwxsdr.log | grep "Spectrum scanning"
   ```

### When radiosondes are active:

You should see in logs:
```
New signal detected: 402.7000 MHz, SNR: 22.3 dB, BW: 4.8 kHz
Starting RS41 decoder for 402.7000 MHz
Telemetry: RS41 T1234567 F12345 51.50740,-0.12780 Alt:15420m
```

And on the web interface:
- Sonde appears in the sidebar
- Marker appears on map
- Flight path is drawn
- Data updates in real-time

---

## Troubleshooting

### Installation Issues

**Problem:** `rtl-sdr` not found after installation

**Solution:**
```bash
sudo apt-get update
sudo apt-get install --reinstall rtl-sdr librtlsdr-dev
```

**Problem:** Build errors during decoder compilation

**Solution:**
```bash
sudo apt-get install build-essential cmake
cd decoders/rs1729
# Rebuild individually
cd rs41 && make clean && make && cd ..
cd rs92 && make clean && make && cd ..
```

**Problem:** Python dependencies fail to install

**Solution:**
```bash
sudo apt-get install python3-dev python3-pip
pip install --upgrade pip
pip install -r requirements.txt
```

### RTL-SDR Issues

**Problem:** `RTL-SDR not available` error

**Solution:**
```bash
# Check if device is detected
lsusb | grep Realtek

# Unload conflicting drivers
sudo rmmod dvb_usb_rtl28xxu rtl2832 rtl2830

# Test device
rtl_test -t
```

**Problem:** Permission denied accessing RTL-SDR

**Solution:**
```bash
sudo usermod -a -G plugdev $USER
# Log out and back in
```

### No Signals Detected

**Problem:** Scanner runs but no signals found

**Solution:**

1. **Verify radiosonde activity:** Check https://radiosondy.info/ for launches in your area
2. **Check antenna:** Ensure it's connected and suitable for 400 MHz
3. **Lower threshold:**
   ```yaml
   detection:
     detection_threshold: 10  # Was 15
   ```
4. **Test with rtl_power:**
   ```bash
   rtl_power -f 402M:404M:10k -i 1 -g 40 test.csv
   ```

### Web Interface Issues

**Problem:** Cannot access web interface

**Solution:**
```bash
# Check if running
sudo netstat -tulpn | grep 5000

# Allow through firewall
sudo ufw allow 5000/tcp

# Try IP instead of hostname
# Get IP: hostname -I
```

**Problem:** Map shows wrong location

**Solution:** Edit `config.yaml` and set correct `default_lat` and `default_lon`

### Service Issues

**Problem:** Service fails to start

**Solution:**
```bash
# Check detailed status
sudo journalctl -u openwxsdr -n 50 --no-pager

# Test manual start
source venv/bin/activate
python3 openwxsdr.py
# Look for error messages
```

### Performance Issues

**Problem:** High CPU usage or system lag

**Solution:** Reduce concurrent decoders in `config.yaml`:
```yaml
receivers:
  max_concurrent: 2  # Reduce from 4
  scan_interval: 10  # Increase from 5
```

---

## Next Steps

### Optimize Configuration

See the [Configuration Guide](docs/CONFIGURATION.md) for detailed tuning:
- Adjust detection thresholds
- Configure frequency ranges for your region
- Tune performance parameters

### Monitor Performance

```bash
# System resources
htop

# Recent activity
tail -50 logs/openwxsdr.log

# Disk usage
df -h
```

### Join OpenWX Network

1. Contact OpenWX.de to register your station
2. Configure your station credentials
3. Your decoded radiosondes will appear on the OpenWX network map

### Updates

To update to a newer version:

```bash
cd ~/OpenWXSDR

# Backup your config
cp config.yaml config.yaml.backup

# Download new version
wget http://api.openwx.de/openwxsdr-x.x.x.tar.gz
tar -xzf openwxsdr-x.x.x.tar.gz

# Restore your config
cp config.yaml.backup config.yaml

# Restart service
sudo systemctl restart openwxsdr
```

---

## Support and Documentation

- **Quick Start:** See `docs/QUICKSTART.md`
- **Configuration:** See `docs/CONFIGURATION.md`
- **Troubleshooting:** See `docs/TROUBLESHOOTING.md`
- **API Reference:** See `docs/API.md`
- **Project Structure:** See `docs/PROJECT_STRUCTURE.md`

### Getting Help

For issues or questions:
1. Check the troubleshooting guide
2. Review logs: `tail -100 logs/openwxsdr.log`
3. Test components: `python3 scripts/test_components.py`

---

## Performance Expectations

**Raspberry Pi 4 8GB:**
- 6-8 concurrent decoders
- Detection range: 100-400 km (line-of-sight dependent)
- CPU usage: ~50% with 4 active sondes

**Raspberry Pi 4 4GB:**
- 4-6 concurrent decoders
- Same detection range
- CPU usage: ~60% with 4 active sondes

**Raspberry Pi 3:**
- 2-3 concurrent decoders
- Detection range: 100-300 km
- Reduce sample rate to 1.2 MSPS

---

## Tips for Best Results

1. **Antenna Placement:** Higher is better, outdoor if possible
2. **Timing:** Check [https://map.openwx.de/](https://map.openwx.de/) for launch schedules
3. **Interference:** Keep away from WiFi routers and computers
4. **Power Supply:** Use official Raspberry Pi power supply (3A for Pi 4)
5. **Cooling:** Ensure adequate cooling, especially for Pi 4 / 5
6. **Frequency Verification:** Double-check radiosonde frequencies for your region

---

**OpenWXSDR v1.0.45** | For the OpenWX.de Network | Happy tracking! 🎈
