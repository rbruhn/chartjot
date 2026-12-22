# Installing Chart Jot on Windows

NinjaTrader runs on Windows, and the journal runs on the same PC inside WSL
(Windows Subsystem for Linux), a small Linux system built into Windows. The
AddOn in NinjaTrader then sends your trades to `http://localhost:8000`, so they
never leave your PC.

This takes about 20 minutes the first time, plus a restart. You'll type
commands into two windows: **PowerShell** (Windows) to install WSL, then
**Ubuntu** (Linux) for the rest.

On a Mac, see [Installing on macOS](install-macos.md) instead.

## 1. Install WSL

WSL is built into Windows but switched off. Microsoft's guides are the
reference for setting it up; the steps below follow them and point to the
right page when something goes wrong.

### Before you start

- **Windows version:** Windows 11, or Windows 10 version 2004 (build 19041)
  or later. To check, press **Win+R**, type `winver` and press Enter. On an
  older Windows 10, update Windows first, or follow Microsoft's
  [manual install steps](https://learn.microsoft.com/en-us/windows/wsl/install-manual).
- **Virtualization turned on:** open **Task Manager** (Ctrl+Shift+Esc) →
  **Performance** → **CPU** and look for **Virtualization: Enabled** at the
  bottom right. If it says *Disabled*, turn it on in your PC's BIOS/UEFI
  settings first; Microsoft's
  [Enable virtualization on Windows](https://support.microsoft.com/windows/c5578302-6e43-4b4b-a449-8ced115f58e1)
  explains how, and your PC maker's support site has the exact keys.
- **An administrator account** on Windows, for the install command.

### Install

Microsoft's guide: **[Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)**.
The short version:

1. Right-click the **Start** button and choose **Terminal (Admin)** or
   **Windows PowerShell (Admin)**.
2. Run:

   ```powershell
   wsl --install
   ```

   This switches on WSL and the Virtual Machine Platform, installs the Linux
   kernel and installs **Ubuntu**.
3. Restart Windows when it's done.

### Create your Linux user

After the restart, **Ubuntu** opens by itself (or open it from the Start
menu) and finishes installing. It asks for a **username** and **password**:

- They're for Linux only and have nothing to do with your Windows account.
  Use a short lowercase username, like `trader`.
- **Nothing appears on screen while you type the password.** That's normal;
  type it and press Enter.
- You'll need this password for the `sudo` commands below.

Microsoft's guide:
[Set up your Linux username and password](https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password)
(including how to reset a forgotten one).

### Check that it worked

In PowerShell (not Ubuntu), run:

```powershell
wsl -l -v
```

You should see **Ubuntu** with **VERSION 2**.

### If something goes wrong

- **Error 0x80370102** (*"a required feature is not installed"*), or
  0x80070003: virtualization is off. See *Before you start*, then restart.
- **`wsl --install` only prints help text:** WSL is already installed, but no
  Linux distribution is. Run `wsl --install -d Ubuntu`.
- **The download sits at 0.0%:** run
  `wsl --install --web-download -d Ubuntu`.
- **Anything else:** Microsoft's
  [WSL troubleshooting guide](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting#installation-issues)
  covers the installation errors one by one.

### Good to know

- **Windows Terminal** (built into Windows 11,
  [free from the Microsoft Store](https://learn.microsoft.com/en-us/windows/terminal/install)
  on Windows 10) makes Ubuntu easier to use: tabs, copy and paste, and
  Ubuntu in the drop-down next to PowerShell.
- **Keep the journal in Linux's own files** (your home folder, `~`), not on
  `C:`; it's much faster. Microsoft explains why under
  [File storage](https://learn.microsoft.com/en-us/windows/wsl/setup/environment#file-storage).
- **Windows doesn't update Ubuntu for you.** Now and then, run
  `sudo apt update && sudo apt upgrade` in Ubuntu.

From now on, open **Ubuntu** from the Start menu (or Windows Terminal)
whenever a step says to run a command.

## 2. Install the tools

In Ubuntu, run each of these.

**Basic tools:**

```bash
sudo apt update && sudo apt install -y git unzip curl
```

**PHP and Composer** (the language the journal is written in, and its package
installer):

```bash
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

Close the Ubuntu window and open a new one, then check that both work:

```bash
php -v
composer -V
```

`php -v` should show 8.4.1 or newer.

**Node.js** (used once during setup to build the pages):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Close and reopen Ubuntu again, then:

```bash
nvm install --lts
node -v
```

`node -v` should show 22 or newer.

## 3. Download and set up the journal

```bash
cd ~
git clone https://github.com/rbruhn/chartjot.git
cd chartjot
composer setup
```

`composer setup` installs everything, creates the settings file (`.env`) and
the database, and builds the pages. Keep the journal in your Linux home folder
(`~/chartjot`) as shown, not under `/mnt/c`; it's much faster there.

### Optional: your name and a password

The settings live in `.env`. To change them:

```bash
nano .env
```

- `CHARTJOT_OWNER_NAME=Trader`: the name in the journal's title
  ("Trader's Trade Journal"). You can also change it later on the Profile page.
- `CHARTJOT_PASSWORD=`: leave it empty for no password. The journal only
  listens on this PC, so other devices can't reach it anyway. Set one if other
  people use this PC, or if you later make the journal reachable from other
  devices.

Save with **Ctrl+O**, **Enter**, then exit with **Ctrl+X**.

## 4. Start the journal

This sets the journal up as two background services in Ubuntu: the web server,
and the queue worker that handles CSV imports. You do it once. From then on the
journal starts by itself whenever Ubuntu starts, with no command to run.

(If you already serve the journal with your own web server and queue worker,
skip this step.)

Paste this whole block into Ubuntu. It asks for your Linux password:

```bash
for job in "web serve --host=127.0.0.1 --port=8000" "queue queue:work --tries=1 --timeout=0"; do
sudo tee /etc/systemd/system/chartjot-${job%% *}.service > /dev/null <<EOF
[Unit]
Description=Chart Jot ${job%% *}
After=network.target

[Service]
User=$USER
WorkingDirectory=$HOME/chartjot
ExecStart=/bin/bash -lic 'rm -f public/hot; exec php artisan ${job#* }'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
done && sudo systemctl daemon-reload && sudo systemctl enable --now chartjot-web chartjot-queue
```

Open **http://localhost:8000** in your browser (Edge, Chrome, …) on Windows.
The first visit creates your journal.

### If something's wrong

- **"System has not been booted with systemd":** your Ubuntu isn't set up to
  run services. Follow Microsoft's
  [Use systemd to manage Linux services with WSL](https://learn.microsoft.com/en-us/windows/wsl/systemd),
  then paste the block again.
- **The page is plain text on a white background:** the journal is looking for
  its styling in the wrong place, because `composer dev` left a file behind.
  Close any window still running `composer dev`, run this, then press
  **Ctrl+F5** in the browser:

  ```bash
  rm -f ~/chartjot/public/hot
  ```

  If it's still plain, run `npm run build` in `~/chartjot` and press
  **Ctrl+F5** again.
- **Anything else:** see what the services say:

  ```bash
  systemctl status chartjot-web chartjot-queue
  journalctl -u chartjot-web -u chartjot-queue -n 50
  ```

## 5. Get the journal ready for NinjaTrader

1. In the journal, open your name (top right) → **Journal Settings**.
2. Set your **time zone** and save. The journal refuses trades until it's set.
3. Under **NinjaTrader intake**, click **Generate new token** and copy
   it somewhere for a moment; it's shown only once.
4. Note the intake URL shown there: `http://localhost:8000/api/v1/trades`.

## 6. Install the AddOn

Follow [Installing or updating](addon.md#installing-or-updating) in the AddOn
guide, then [First-time setup](addon.md#first-time-setup): paste the intake
URL and the token into the AddOn's **Settings**.

Your accounts appear in the journal on their first trade; see
[Notes](addon.md#notes).

## 7. Start Ubuntu with Windows (optional)

The journal runs while Ubuntu runs, and Windows shuts Ubuntu down shortly after
you close its last window. Without this step, open Ubuntu each day and leave
its window open. With it, Windows starts Ubuntu in the background when you sign
in, and at 7:00 each morning in case it had stopped.

Right-click **Start** → **Terminal (Admin)** or **Windows PowerShell (Admin)**,
and run:

```powershell
$action = New-ScheduledTaskAction -Execute "conhost.exe" -Argument "--headless wsl.exe --exec sleep infinity"
$triggers = @(
    (New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"),
    (New-ScheduledTaskTrigger -Daily -At 7:00am)
)
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -WakeToRun
Register-ScheduledTask -TaskName "Chart Jot" -Action $action -Trigger $triggers -Settings $settings -Force
Start-ScheduledTask -TaskName "Chart Jot"
```

- **Another time:** change `7:00am` and run the block again.
- **More than one Linux distribution:** this starts the default one, marked `*`
  by `wsl -l -v`. For another, put its name after `wsl.exe`, for example
  `wsl.exe -d Ubuntu --exec`.
- **Sleep:** the task wakes a sleeping PC if Windows allows wake timers. It
  can't turn on a PC that's shut down, and you have to be signed in (a locked
  screen is fine).
- **To undo it:** `Unregister-ScheduledTask -TaskName "Chart Jot"`.

## Every day

- **If you did step 7:** nothing to start.
- **If you didn't:** open Ubuntu and leave its window open. The journal starts
  with it.

Before you trade, check that http://localhost:8000 opens.

If you submit a trade while the journal isn't running, the AddOn tries three
times and then marks it **Failed**. Nothing is lost: start Ubuntu and
click **Retry** on the Chart Jot form.

## Updating

In Ubuntu:

```bash
sudo systemctl stop chartjot-web chartjot-queue
cd ~/chartjot
git pull
composer install
php artisan migrate --force
npm install
npm run build
sudo systemctl start chartjot-web chartjot-queue
```

The AddOn is updated separately; see
[Installing or updating](addon.md#installing-or-updating).

**Used to start the journal with `composer dev`?** You don't need it any more.
Stop it, then do step 4 once. If you had set up the "Chart Jot" scheduled task,
do step 7 again too; it replaces the old one.

## Backing up

Your whole journal is in two places inside `~/chartjot`:

- `database/database.sqlite`: trades, notes, accounts and settings
- `storage/app/`: chart images and uploads

Stop the journal first, so the database isn't being written while you copy it:

```bash
sudo systemctl stop chartjot-web chartjot-queue
```

Then copy both somewhere safe. To open the folder in File Explorer:

```bash
cd ~/chartjot
explorer.exe .
```

Start the journal again when you're done:

```bash
sudo systemctl start chartjot-web chartjot-queue
```
