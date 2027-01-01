<h1 align="center">SteamCDN "clienticon" Tool</h1>
<p align="center">Download missing Steam shortcut icons for the games and applications in your library.</p>

If you already have a list of Steam app IDs, put one ID per line in `app_ids.txt` and [download the icons](#download-the-icons-from-steam). You only need a Steam Web API key to build the list from your account.

The tool queries SteamCMD for the icon identifier and downloads the file from Steam's CDN. I used SteamDB to understand how Steam constructs the URL. The script makes no requests to SteamDB.

## Requirements

- [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD) (must be added to your PATH)
- [Python](https://www.python.org/downloads/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html). The [mise configuration](mise.toml) selects Python 3.11.
- Python packages listed in [requirements.txt](requirements.txt)

---

## Installation & Setup

### 1. SteamCMD

- [Download SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD).
- Add the `SteamCMD` folder path to your system's environment variable (`PATH`).

### 2. Python Dependencies

Install dependencies using `pip`:

```bash
pip install -r requirements.txt
```

---

## Configuration

### Step 1: Steam Web API Key & Steam64 ID

- Register your Steam Web API Key from:
  [Steam Web API key registration](https://steamcommunity.com/dev/apikey)
  *(Any domain name is acceptable.)*

- Obtain your Steam64 ID from:
  [Steam ID lookup](https://steamid.xyz)

### Step 2: Populate Owned Games List

- Modify `get_owned_app_ids.py` to include your **Steam Web API Key** and **Steam64 ID**.
- Generate your owned app IDs by running:

```bash
python get_owned_app_ids.py
```

- This will create or overwrite `owned_app_ids.txt`.

---

## Download the icons from Steam

If you used the account lookup, copy `owned_app_ids.txt` to `app_ids.txt`. Otherwise, keep your own list. The script saves the downloaded files in `icons/`.
- Run the download script:

```bash
python main.py
```

*(The download process may take several minutes depending on your library size.)*

---

## Applying the Icons

After downloading is complete:

- Copy all downloaded icons from the `icons` folder into your Steam icons folder. Default Steam directory:

```
C:\Program Files (x86)\Steam\steam\games
```

- Your desktop shortcuts should now correctly display their original icons.

---

## Troubleshooting

If shortcuts are still missing icons:

- Run the provided registry script `url.reg`.  
  *(May resolve common registry-related icon issues.)*

- Delete your icon cache and restart Explorer:
  1. Press `Win + R` to open the Run dialog.
  2. Paste the following path and press Enter:
     ```
     %localappdata%
     ```
  3. Locate and delete the file `IconCache.db`.
  4. Open Task Manager (`Ctrl + Shift + Esc`), find `explorer.exe` under the Processes tab, select it, and click **Restart**.

## License

See the [Apache License 2.0](LICENSE).
