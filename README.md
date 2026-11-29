# YoubaoPlayer — Photo Album Player

A lightweight local photo/video album player that supports random playback, touch controls on mobile, and remote access over the internet via intranet tunneling.

## Features

- **Partial loading** — randomly picks 50 items from a large media library to avoid lag from loading everything at once
- **Random playback** — plays in random order; "shuffle" re-samples a new random batch each time
- **Mode switching** — three playback modes: All / Photos / Videos
- **Mobile-friendly** — swipe to switch, double-tap to pause, enlarged buttons for finger taps
- **Video clips** — long videos are automatically clipped into a random 30-second segment for playback
- **Keyboard controls** — arrow keys, Space, P, H, R, and other shortcuts are supported
- **Intranet tunneling** — remote access via SSH reverse tunnel or frp
- **Daemon** — auto-restarts on service failure to keep it running 24/7

## Quick start

### 1. Prepare media files

Put photos and videos into the `media` directory (subdirectories are supported):

```
YoubaoPlayer/
├── media/
│   ├── photo1.jpg
│   ├── photo2.jpg
│   ├── Featured/
│   │   └── photo3.jpg
│   └── video1.mp4
```

### 2. Configure the media directory

Edit `config.json`:

```json
{
  "media_dir": "D:\\Youbao"
}
```

Or simply put your photos/videos into the `media/` folder in the project directory.

### 3. Quick configuration (recommended)

**Finish all settings in one click:**

1. Right-click `setup_autostart.bat`
2. Select "**Run as administrator**"
3. Follow the prompts to enter the VPS information
4. Environment variables, media list, and auto-start configuration are completed automatically

---

### 4. Manual start (optional)

**Windows (PowerShell):**

```powershell
# Set environment variables (first use)
$env:VPS_IP = "your.vps.ip.address"
$env:VPS_USER = "root"  # optional, defaults to root

# Start
.\start.ps1
```

**Windows (batch):**

```batch
:: Set environment variables (first use)
set VPS_IP=your.vps.ip.address
set VPS_USER=root
set SSH_PASS=your_ssh_password

:: Start
start.bat
```

---

### 5. Manage the service

**Restart the service:**
- Double-click `restart.bat` to run it
- Automatically stops and restarts all services

**Disable auto-start:**
- Right-click `autostart_remove.bat`
- Select "Run as administrator"

**View the task:**
- Run `taskschd.msc` to open Task Scheduler
- Find the "YoubaoPlayer" task

**Reconfigure:**
- Just run `setup_autostart.bat` again

**Manual configuration:**

```bash
# Generate the media list (first run or after adding files)
python manifest_generator.py

# Start the local server
python server.py

# Start the SSH reverse tunnel (remote access)
ssh -R 127.0.0.1:18080:127.0.0.1:8900 -N root@your-vps-ip
```

Open the browser and go to `http://127.0.0.1:8900/`

## Controls

| Action | Description |
|------|------|
| Swipe left/right | Previous / next |
| Swipe up/down | Show / hide the control bar |
| Double-tap the screen | Pause / resume |
| ⏮/⏭ | Previous / next |
| ⏸ | Pause / resume |
| 🎬 | Switch All / Photos / Videos mode |
| 5 sec | Change dwell time (3/5/8/12 sec) |
| 🔀 | Toggle random / sequential playback |
| 🔄 | Shuffle (re-sample a random batch of 50) |
| 👁 | Hide / show the control bar |

## Keyboard shortcuts

| Key | Function |
|------|------|
| ←/→ | Switch image |
| Space | Next |
| P | Pause / resume |
| H | Hide / show the control bar |
| R | Shuffle |

## Intranet tunneling (remote access)

### Option 1: SSH reverse tunnel

Run locally:

```bash
ssh -R 127.0.0.1:18080:127.0.0.1:8900 -N root@your-vps-ip
```

Configure Nginx on the VPS:

```nginx
location ^~ /youbaoplayer/ {
    proxy_pass http://127.0.0.1:18080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_read_timeout 86400;
}
```

### Option 2: frp

Configure `frpc.ini`:

```ini
[common]
server_addr = your-vps-ip
server_port = 7000

[youbao]
type = tcp
local_ip = 127.0.0.1
local_port = 8900
remote_port = 18080
```

## Project structure

```
YoubaoPlayer/
├── index.html           # Player page
├── server.py            # HTTP server
├── manifest_generator.py # Media list generator
├── manifest.json        # Media list (auto-generated)
├── media/               # Media files directory
└── README.md
```

## Tech stack

- Frontend: vanilla HTML5 + CSS3 + JavaScript
- Backend: Python 3 + http.server
- Transport: SSH reverse tunnel / frp

## License

MIT License
