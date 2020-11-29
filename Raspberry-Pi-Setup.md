## Raspberry Pi Setup Guide (without Allegro / OpenGL)
_Thanks to Matt @mkeefe for this guide_

### Step 1: Update your Raspberry Pi

```bash
sudo apt-get update
sudo apt-get upgrade
```

### Step 2: Install Allegro5 (to satisfy dependencies)

```bash
sudo apt-get install liballegro5-dev
```

### Step 3: Download instrument panel

```bash
cd ~
mkdir src
cd src
git clone -b v1.3.5 https://github.com/scott-vincent/instrument-panel.git .
cd instrument-panel
```

### Step 4: Config instrument panel

Open `instrument-panel/instrument-panel.cpp`

Change this line otherwise you'll only see a black screen when running the app.

```cpp
const bool UseOpenGL_ES3 = true; to const bool UseOpenGL_ES3 = false;
```
### Step 5: Build

```bash
./make.sh
```
Edit `instrument-panel/settings/instrument-panel.json` and set the host IP Address

### Step 6: Run!
```bash
./run.sh
```

***

> Note: You may need to change the graphics memory on your Pi, I noticed some slow redraw in a couple of occasions. However this is unconfirmed as I also suspect it could be my network as the entire world is online right now in my house!
> Hope this helps someone!
> Matt
