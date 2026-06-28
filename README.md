# ⟨LTC⟩ Litecoin Core Full Node — Raspberry Pi Install Guide

> **Run your own Litecoin node 24/7 on a Raspberry Pi for ~$80.**  
> No technical background required. Every command can be copied and pasted directly into your terminal.

**Litecoin Core v0.21.5.5 · Raspberry Pi OS (64-bit Bookworm)**

---

## Why Run a Full Node?

A Litecoin full node downloads and independently verifies every block and transaction ever made on the network. By running one you:

- 🔵 Help decentralize and strengthen the Litecoin network
- 🔒 Verify your own transactions without trusting anyone else
- 🌐 Support other wallets and nodes that connect to yours
- 💪 Preserve financial sovereignty — your node, your rules

---

## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Raspberry Pi | Pi 3B+ (1GB RAM) | **Pi 4 (4GB RAM)** ✓ |
| microSD Card | 16GB Class 10 | **32GB+ A1/A2 rated** ✓ |
| External Storage | 500GB USB drive | **1TB USB SSD** ✓ |
| Power Supply | Pi-compatible 5V | **Official Pi 4 USB-C PSU** ✓ |
| Cooling | None | Heatsink or fan case |
| Network | Wi-Fi | **Ethernet (more reliable)** ✓ |

> ⚠️ **Use a USB SSD, not a spinning hard drive.** SSDs handle blockchain sync dramatically faster and are far more reliable long-term. A standard 2.5" SATA SSD in a USB 3.0 enclosure works perfectly. Make sure the enclosure uses the **blue USB 3.0 ports** on the Pi 4.

---

## Before You Start

Not sure which Pi you have or which binary to download? Run this after setup to check your architecture:

```bash
uname -m
```

- `aarch64` → you have a **64-bit** system → use the `aarch64` binary below ✓
- `armv7l` → you have a **32-bit** system → use the `arm-linux-gnueabihf` binary below

---

## Step 1 — Flash Raspberry Pi OS

1. Download **Raspberry Pi Imager** from [raspberrypi.com/software](https://www.raspberrypi.com/software/)
2. Insert your microSD card into your computer
3. Open Imager → click **Choose OS** → select **"Raspberry Pi OS (64-bit)"**
4. Click **Choose Storage** → select your microSD card
5. Click the **gear icon ⚙** before writing — this is important:
   - Set your **hostname** (e.g. `litecoin-node`)
   - **Enable SSH** ← critical if you want to manage it remotely
   - Set your **username and password**
   - Configure **Wi-Fi** if not using Ethernet
6. Click **Write** and wait for it to finish
7. Insert microSD into your Pi and power it on

> 💡 **Tip:** With SSH enabled you can manage the node from any computer on your network — no keyboard or monitor needed after the first boot. To connect: `ssh pi@raspberrypi.local`

---

## Step 2 — Update the System

SSH into your Pi (or open a terminal on it directly) and run:

```bash
sudo apt update && sudo apt full-upgrade -y
```

When it finishes, reboot:

```bash
sudo reboot
```

Wait about 30 seconds, then SSH back in and continue.

---

## Step 3 — Prepare the External USB Drive

The Litecoin blockchain is ~80–100GB and growing. It **must** live on your external USB drive — not the microSD card.

### 3a — Plug in your drive and identify it

```bash
lsblk
```

You'll see output like this:

```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda           8:0    0 953.9G  0 disk
mmcblk0     179:0    0  29.7G  0 disk
├─mmcblk0p1 179:1    0   256M  0 part /boot
└─mmcblk0p2 179:2    0  29.5G  0 part /
```

Your external drive is `sda` (or possibly `sdb`). The `mmcblk0` entries are your microSD card — **do not touch those**.

> ⚠️ **STOP AND VERIFY:** Confirm the size shown next to `sda` matches your external drive before continuing. If you format the wrong device you will lose its data permanently.

### 3b — Format the drive

> ⚠️ **Skip this step if your drive already has data on it that you want to keep.** Only do this on a blank drive.

```bash
# Replace sda with your actual device name
sudo mkfs.ext4 /dev/sda
```

Type `y` when prompted to confirm.

### 3c — Create a mount point and mount the drive

```bash
sudo mkdir -p /mnt/litecoin
sudo mount /dev/sda /mnt/litecoin
```

Verify it worked:

```bash
df -h /mnt/litecoin
```

You should see your drive's total size listed.

### 3d — Set up auto-mount on boot

First, get your drive's permanent UUID:

```bash
sudo blkid /dev/sda
```

You'll see something like:

```
/dev/sda: UUID="cb278eba-0a3e-45a8-bac7-6271521e82c0" TYPE="ext4"
```

Copy the UUID value (the part inside the quotes). Now edit fstab:

```bash
sudo nano /etc/fstab
```

Add this line at the very bottom — **replace `YOUR-UUID-HERE` with the value you just copied:**

```
UUID=YOUR-UUID-HERE  /mnt/litecoin  ext4  defaults,nofail  0  2
```

Save and exit: press `Ctrl+X`, then `Y`, then `Enter`.

Test it:

```bash
sudo mount -a && echo "Mount OK"
```

If you see `Mount OK` you're good. If you see an error, double-check the UUID was copied correctly.

> 💡 **What is nofail?** This option means your Pi will still boot normally even if the drive is unplugged. Without it, a missing drive can cause the Pi to hang at boot and become unreachable over SSH.

---

## Step 4 — Download Litecoin Core v0.21.5.5

### 4a — Download the binary for your Pi

**For Pi 4 with 64-bit OS (most common):**

```bash
cd /home/pi
wget https://download.litecoin.org/litecoin-0.21.5.5/linux/litecoin-0.21.5.5-aarch64-linux-gnu.tar.gz
```

**For Pi 3 or Pi 4 with 32-bit OS:**

```bash
cd /home/pi
wget https://download.litecoin.org/litecoin-0.21.5.5/linux/litecoin-0.21.5.5-arm-linux-gnueabihf.tar.gz
```

### 4b — Extract and install

**If you downloaded the 64-bit (aarch64) version:**

```bash
tar xzf litecoin-0.21.5.5-aarch64-linux-gnu.tar.gz
sudo cp litecoin-0.21.5.5/bin/litecoind /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-qt /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-cli /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-tx /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-wallet /usr/local/bin/
```

**If you downloaded the 32-bit (arm) version:**

```bash
tar xzf litecoin-0.21.5.5-arm-linux-gnueabihf.tar.gz
sudo cp litecoin-0.21.5.5/bin/litecoind /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-qt /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-cli /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-tx /usr/local/bin/
sudo cp litecoin-0.21.5.5/bin/litecoin-wallet /usr/local/bin/
```

Verify the installation:

```bash
litecoind --version
```

You should see: `Litecoin Core version v0.21.5.5`

---

## Step 5 — Configure Litecoin Core

Create the config directory:

```bash
mkdir -p ~/.litecoin
```

Open the config file:

```bash
nano ~/.litecoin/litecoin.conf
```

Paste in the following:

```
# Litecoin Core Configuration

# Store blockchain on the external drive
datadir=/mnt/litecoin

# Enable RPC server (needed for litecoin-cli commands)
server=1

# Limit RAM usage - important for Raspberry Pi
dbcache=450

# Allow connections from other nodes
listen=1
```

Save and exit: `Ctrl+X`, then `Y`, then `Enter`.

---

## Step 6 — Set Up a Shortcut

Add a convenient alias so you don't have to type the full path every time:

```bash
nano ~/.bashrc
```

Scroll to the very bottom and add:

```bash
alias litecoin-qt='litecoin-qt -datadir=/mnt/litecoin'
```

Save and exit, then activate it:

```bash
source ~/.bashrc
```

---

## Step 7 — Launch Litecoin Core

### Option A — With a monitor attached (GUI)

```bash
litecoin-qt &
```

### Option B — Headless / SSH (recommended for always-on node)

```bash
litecoind -datadir=/mnt/litecoin -daemon
```

Check sync progress:

```bash
litecoin-cli -datadir=/mnt/litecoin getblockchaininfo
```

Look for `"blocks"` vs `"headers"` in the output. When they match, you are **fully synced**. 🎉

> ⏱️ **How long does sync take?** The initial sync downloads the entire blockchain (~80–100GB). This typically takes **12–48 hours** depending on your internet speed and Pi model. Just leave it running — you can check progress any time with the command above.

---

## Step 8 — Auto-Start on Boot (Recommended)

This sets up Litecoin Core to start automatically every time your Pi powers on.

Create the service file:

```bash
sudo nano /etc/systemd/system/litecoind.service
```

Paste in the following (if your username is not `pi`, replace it below):

```ini
[Unit]
Description=Litecoin Core Daemon
After=network.target mnt-litecoin.mount
Requires=mnt-litecoin.mount

[Service]
User=pi
ExecStart=/usr/local/bin/litecoind -datadir=/mnt/litecoin
ExecStop=/usr/local/bin/litecoin-cli -datadir=/mnt/litecoin stop
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

Save and exit, then enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable litecoind
sudo systemctl start litecoind
```

Check that it's running:

```bash
sudo systemctl status litecoind
```

You should see `active (running)` in green.

---

## Useful Commands

| Command | What it does |
|---------|-------------|
| `litecoin-cli -datadir=/mnt/litecoin getblockchaininfo` | Show sync status and block height |
| `litecoin-cli -datadir=/mnt/litecoin getnetworkinfo` | Show peer connections |
| `litecoin-cli -datadir=/mnt/litecoin getpeerinfo` | List all connected peers |
| `litecoin-cli -datadir=/mnt/litecoin getwalletinfo` | Show wallet balance |
| `litecoin-cli -datadir=/mnt/litecoin stop` | Gracefully shut down the node |
| `df -h /mnt/litecoin` | Check remaining disk space |
| `free -h` | Check available RAM |
| `sudo systemctl status litecoind` | Check if the daemon is running |
| `sudo journalctl -u litecoind -f` | Watch live node logs |

---

## Troubleshooting

### Drive not showing up after reboot

```bash
lsblk
```

If your drive is missing, try unplugging and replugging it, then:

```bash
dmesg | tail -20
```

This shows recent USB events — you should see the drive being detected. If nothing appears, try a different USB port (use the blue USB 3.0 ports on Pi 4) or check your USB-to-SATA adapter for damage.

### Node won't start — "data directory does not exist"

Your drive probably isn't mounted. Check:

```bash
df -h /mnt/litecoin
```

If it's not listed, mount it manually:

```bash
sudo mount -a
```

Then try starting the node again.

### Sync is very slow

- Switch to **Ethernet** instead of Wi-Fi — this alone can double sync speed
- Make sure you're using a **USB SSD**, not a spinning hard drive
- Check available RAM: `free -h` — you need at least 500MB free during sync
- The first phase (syncing headers) goes fast. The block download phase is slower — this is normal.

### Checking disk space

```bash
df -h /mnt/litecoin
```

The blockchain is currently ~80–100GB. A 1TB drive gives you plenty of headroom for years of growth.

### Upgrading to a newer version

Always stop the node gracefully before upgrading:

```bash
litecoin-cli -datadir=/mnt/litecoin stop
# or if using systemd:
sudo systemctl stop litecoind
```

Then download the new version, extract it, and copy the new binaries over the old ones (same commands as Step 4). Restart when done.

> ⚠️ **Never kill the node process with `kill -9` or pull the power during sync.** This can corrupt the chainstate database and require a full resync from scratch.

---

## Keeping Your Node Updated

The Litecoin network has seen critical security patches in 2025–2026 related to MWEB (MimbleWimble Extension Blocks). Running an outdated node puts your wallet and the broader network at risk.

**Watch for new releases:**
- ⭐ Star and watch [github.com/litecoin-project/litecoin](https://github.com/litecoin-project/litecoin) to get notified of new releases
- Follow [@LTCFoundation](https://x.com/LTCFoundation) on X

---

## Resources

- 🌐 **Official site:** [litecoin.org](https://litecoin.org)
- 💻 **Source code:** [github.com/litecoin-project/litecoin](https://github.com/litecoin-project/litecoin)
- 📖 **Release notes:** [blog.litecoin.org](https://blog.litecoin.org)
- 💬 **Community:** [reddit.com/r/litecoin](https://reddit.com/r/litecoin) · [discord.gg/litecoin](https://discord.gg/litecoin)

---

*Thank you for supporting the Litecoin network. Every node matters. 🔵*
