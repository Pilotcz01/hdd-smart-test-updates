# HDD smart test v3.3.4 — Uživatelská a technická dokumentace

**© 2026 Jiří Bouda / Pilot Company — All Rights Reserved / Všechna práva vyhrazena**

*(Plně formátovaná webová verze této dokumentace je k dispozici také v souboru [DOKUMENTACE.html](DOKUMENTACE.html). Rychlý přehled a instalaci najdete v [README.md](README.md) a aktuální balíčky na [GitHub Releases](https://github.com/Pilotcz01/hdd-smart-test-updates/releases/latest).)*

---

## 1. Přehled programu a novinky v3.3.4

**HDD smart test** (Pilot Company) je multiplatformní (**Windows 10/11 & Linux — Fedora, Linux Mint, Ubuntu, Debian, Arch, openSUSE**) diagnostická a servisní aplikace pro pevné disky (HDD), SATA/NVMe SSD, USB úložiště a disková pole (Windows Storage Spaces, Windows dynamické disky / LDM softwarový RAID, Linux `mdadm` / `LVM`).

### Hlavní novinky verze 3.3.4
- **Zamčení aktualizačního kanálu v dialogu O programu (`gui/update_dialog.py`):** editovatelné textové pole `QLineEdit` pro URL aktualizací bylo nahrazeno čistým needitovatelným štítkem `QLabel` (`GitHub Releases (Pilotcz01/hdd-smart-test-updates)`), takže uživatel nemůže adresu omylem smazat ani přepsat.
- **Bezpečnostní posílení auto-updateru (`updater.py`, `gui/update_dialog.py`):**
  - **Povinné ověření SHA-256 před spuštěním instalátoru:** stažený balíček je během přenosu hashován (`hashlib.sha256`) a před spuštěním striktně ověřen vůči očekávanému kontrolnímu součtu z `version.json` nebo `.sha256` assetu přes `hmac.compare_digest()`; při absenci nebo neshodě hashe je soubor smazán a instalace zablokována.
  - **Striktní HTTPS (TLS ≥ 1.2) a whitelist oficiálních GitHub domén:** všechna síťová volání aktualizátoru vynucují explicitní TLS kontext (`TLSv1_2+`, ověření certifikátu i hostname) a povolují výhradně `https://` na oficiálních GitHub doménách (`github.com`, `api.github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`, `github-releases.githubusercontent.com`) včetně každého přesměrování.
  - **Unikátní dočasná složka a sanitizace názvu souboru:** stažený instalátor i externí aktualizační skripty se generují v unikátní dočasné složce vytvořené přes `tempfile.mkdtemp(prefix="hdd_smart_upd_")` a názvy souborů jsou sanitizovány proti path traversal (`../`) i shell metaznakům (`sanitize_update_filename()`).
- **Ověření plynulého restartu po tiché aktualizaci (`installer/inno_setup.iss`, `updater.py`):** odstraněn flag `skipifsilent` z `[Run]` a zachováno automatické spuštění nové verze po `/SILENT` instalaci (`skipifnotsilent`) spolu s vyčištěným prostředím bez `_PYI_*` / `PYI_*` / `MEIPASS` v `.cmd` (Windows) i `.sh` (Linux).

### Hlavní novinky verze 3.3.3
- **Výchozí tmavý režim (Dark Mode) při prvním spuštění:** když ještě neexistuje uložený `config.json` nebo v něm chybí klíč `theme`, aplikace se spustí vždy ve výchozím tmavém motivu (`dark`). Světlý režim zůstává dostupný přepínačem v hlavičce a uložená uživatelská volba má při dalších spuštěních vždy přednost.
- **Automatická detekce jazyka podle OS a státu při prvním spuštění (`i18n.py`):** při absenci klíče `language` v `config.json` aplikace automaticky detekuje jazyk a zemi uživatele kombinací Windows `GetUserDefaultUILanguage()`, Qt `QLocale.system().name()`, proměnných prostředí a `locale.getlocale()`. Podporuje přesné varianty angličtiny (`en_GB` → `en-GB`, ostatní `en_*` → `en-US`) i mapování podle kódu jazyka a země (`cs`/`_CZ` → `cs`, `sk`/`_SK` → `sk`, `de`/`_DE`/`_AT` → `de`, `pl`/`_PL` → `pl` atd. pro všech 25 jazyků) s výchozím fallbackem na `en-US` (*Angličtina US*). V přepínači jazyků je *Angličtina US* na 1. pozici; ručně uložená volba v `config.json` má vždy přednost.
- **Oprava spolehlivého spuštění instalátoru při auto-aktualizaci na Windows i Linuxu (`updater.py`, `installer/inno_setup.iss`):**
  - Na Windows generuje aktualizační skript `hdd_smart_update.cmd` (UTF-8 bez BOM) v unikátní dočasné složce (`tempfile.mkdtemp`), spuštěný s čistým prostředím bez `_PYI_*` / `PYI_*` / `MEIPASS` a příznakem `CREATE_NEW_CONSOLE`. Skript počká na ukončení PID staré instance a spustí Inno Setup příkazem `start "" /WAIT "%SETUP_EXE%" /SILENT /CLOSEAPPLICATIONS /FORCECLOSEAPPLICATIONS`.
  - V `installer/inno_setup.iss` sekce `[Run]` zajišťuje automatické spuštění nové verze i v tichém režimu (`/SILENT`) s vyčištěným prostředím (`ClearPyInstallerEnv()` v `InitializeSetup`).
  - Na Linuxu aktualizační `.sh` skript v unikátní dočasné složce (`tempfile.mkdtemp`, `chmod +x`, `start_new_session=True`, `unset _PYI_*`) bezpečně přepíše balíček (`.tar.gz`, `.deb`, `.rpm` přes `pkexec`/`sudo`) a znovu spustí aplikaci na pozadí.

### Hlavní novinky verze 3.3.2
- **Oprava chyby PyInstalleru po aktualizaci na Windows i Linuxu (`Security validation failure: invalid originating onefile parent process (PID not found)!`):** před spuštěním externího aktualizačního skriptu (`.cmd` na Windows / `.sh` na Linuxu) se v `updater.py` vyčistí prostředí (`build_clean_subprocess_env()`) od proměnných `_PYI_*`, `PYI_*` a `MEIPASS`; vyčištění proměnných probíhá pro jistotu i na úrovni shellu přímo v generovaném `.cmd` / `.sh` skriptu i v `install-linux.sh` a vygenerovaném spouštěči `~/.local/bin/hdd-smart-test`. Nově nainstalovaná verze se tak vždy spustí čistě bez chyby chybějícího rodičovského PID.
- **Vlastní vykreslovací delegát `HeaderComboPopupDelegate` pro rozbalovací seznam jazyků a disků ve světlém režimu (`gui/main_window.py`):** vlastní `QStyledItemDelegate` s přímým vykreslením pozadí, vlajky i textu v metodě `paint()` garantuje ostrý kontrast tmavého textu (`#0f172a`) na bílém pozadí (`#ffffff`), hover (`#eff6ff` / `#1d4ed8`) a výběr (`#2563eb` / `#ffffff`) bez ohledu na dědění stylů z tmavé horní lišty `#1E293B` na Windows i Linuxu. Tmavý režim zůstává nezměněn.
- **Pořadí jazyků v seznamu (`Angličtina US` na 1. pozici, výchozí jazyk zůstává čeština `cs`):** v přepínači jazyků je na prvním místě `Angličtina US` (`en-US`), zatímco při prvním spuštění aplikace bez uloženého `config.json` (nebo bez klíče `language`) zůstává výchozí jazyk nastavený natvrdo na češtinu (`DEFAULT_APP_LANGUAGE = "cs"`).

### Hlavní novinky verze 3.3.1
- **Oprava čitelnosti rozbalovacího seznamu jazyků ve světlém režimu (Light Mode):** v hlavičkovém `QComboBox#langCombo` (i výběru disků) byly opraveny styly `QAbstractItemView` / `QListView` a explicitní `QPalette` popup nabídky tak, aby položky měly vždy kontrastní tmavý text (`#0f172a`) na bílém pozadí (`#ffffff`), světle modrý hover (`#eff6ff` / `#1d4ed8`) a modrý výběr (`#2563eb` / `#ffffff`). Tmavý režim zůstává beze změny a plně čitelný.
- **Výchozí jazyk aplikace natvrdo čeština (`cs`):** při prvním spuštění programu (když ještě neexistuje `config.json` nebo v něm chybí klíč `language`) se aplikace spustí vždy v češtině (`cs`), bez závislosti na jazyku operačního systému.
- **Automatická kontrola aktualizací při startu + bezpečné přepsání běžící aplikace (Windows i Linux):**
  - Při každém spuštění programu proběhne na pozadí v samostatném vlákně (`QThread`, timeout `5 s`, tiché ošetření offline režimu) kontrola nejnovějšího vydání v repozitáři `Pilotcz01/hdd-smart-test-updates` (`version.json` i GitHub API `releases/latest` / `tag_name`).
  - Při dostupnosti novější verze se pod horní lištou zobrazí výrazná oznamovací lišta s tlačítkem **Aktualizovat nyní** (plně lokalizováno do všech 25 jazyků).
  - Instalátor/balíček se stáhne atomicky do dočasné složky a spustí přes externí oddělený aktualizační skript (`.cmd` na Windows s čekáním na ukončení běžícího PID, vyžádáním UAC práv `RunAs` pro `Program Files` a `CloseApplications=force`; `.sh` na Linuxu s podporou `.tar.gz`/`install-linux.sh`, `.deb`, `.rpm` a `pkexec`), čímž nedochází k chybě `Access Denied` ani zablokování souborů.

### Hlavní novinky verze 3.3.0 (a 3.2.0)
- **Kompletně přepracovaný světlý režim (Light Theme napříč všemi 7 záložkami, tmavý režim beze změny):** hlavní pozadí `#EEF2F6`, tmavě břidlicová horní lišta `#1E293B` se světlým textem `#F8FAFC`, moderní pilulkové záložky (`#E2E8F0` / aktivní `#2563EB`), vyvýšené bílé karty `QGroupBox` (`#FFFFFF`, `1px solid #CBD5E1`, `10px`), čisté šipky `QComboBox`/`QSpinBox` (`#F1F5F9` / `#334155`), zaoblený `QProgressBar` s modrým gradientem, plovoucí kontextové menu s ikonami kopírování, smaragdové pilulkové štítky *Dobrý / OK* (`#15803D` na `#DCFCE7`), bílé pozadí grafů a mapy sektorů s 1px mezerami, světlé varovné bannery (`#FEF2F2` / `#DC2626`), barevný štítek verdiktu v Servisu a barevně zvýrazněné úrovně logů (`INFO` `#2563EB`, `DEBUG` `#64748B`, `WARNING` `#B45309`, `ERROR` `#DC2626`).
- **Čistý zelený indikátor stavu „Dobrý“ bez fajfky:** sytě zelený plný kruh a zelený levý proužek (`#22c55e`) pro *Dobrý*, oranžový (`#f59e0b`) pro *Pozor*, červený (`#ef4444`) pro *Kritický/Špatný* a šedý (`#64748b`) pro *Neznámý* — na horních kartách disků, na hlavní kartě *Stav disku* i na ikoně v System Tray.
- **Čitelné obchodní názvy disků, stručné linuxové štítky a kontextové menu pravého tlačítka myši:** na horních kartách disků i v horním výběru zůstávají vždy stručné a jednotné názvy (Windows i Linux, např. `[Disk 0 • /] NVMe • Verbatim Vi3000 256GB • 238.5 GB`, `[Disk 1]`, `[Disk 3] Seagate Exos X18 18TB`; přípojné body jako `/boot/efi` nebo `swap` jsou pouze v řádku *Souborové systémy a přípojné body*). Převodník názvů odstraňuje obecné fráze z firmwaru (`Internal PCIe NVMe M.2 SSD`, `Solid State Drive`, `NVMe SSD`) a rozpoznává i značky Verbatim, SK hynix, Kioxia, WD SN*, Lexar aj. Pravým kliknutím na kartu disku se zobrazí přesný nezkrácený kód modelu, cesta zařízení (`/dev/nvme0n1`), sériové číslo (`S/N: ...`) a akce pro kopírování do schránky (lokalizováno do všech 25 jazyků).
- **Uživatelsky přívětivá instalace pro Linux (Fedora, Mint, Ubuntu, Debian, Arch):** archiv `02_Linux/hdd-smart-test-3.3.4-linux.tar.gz` obsahuje přímo v kořenu soubory `JAK_NAINSTALOVAT.txt`, `HOW_TO_INSTALL.txt` a klikací spouštěč `INSTALOVAT.desktop` (`+x`, `Terminal=true`), který otevře terminál, spustí `./install-linux.sh` a po dokončení počká na stisk Enter.
- **Detekce RAID polí (Windows LDM / Storage Spaces i Linux mdadm / LVM) a souborových systémů:** zobrazuje `Windows RAID 1 (NTFS)`, `Linux mdadm RAID 1 (ext4)`, `Linux LVM (XFS)`, `NTFS`, `exFAT`, `FAT32`, `ReFS`, `ext4`, `Btrfs`, `XFS`, `swap`, `RAW / Neformátováno` i tabulku oddílů (`GPT` / `MBR`).
- **Okamžité přepínání disků přes asynchronní cache:** kliknutí na kartu disku okamžitě vykreslí data z paměťové cache `SmartCache` (žádné synchronní `smartctl`/WMI/`lsblk` v hlavním vlákně); aktualizace běží paralelně na pozadí (`ThreadPoolExecutor` / `QThreadPool`) a oddíly se načítají líně až při zobrazení záložky *Správa oddílů*.
- **Monitoring na pozadí, System Tray, autostart a notifikace (Windows + Linux):** dynamická tray ikona dle nejhoršího disku, menu (*Otevřít*, *Zkontrolovat nyní*, *Ukončit*), bezpečné ošetření Linux DE bez tray, autostart minimalizovaně (Windows Plánovač úloh / `HKCU\...\Run`, Linux `~/.config/autostart/hdd-smart-test.desktop`) a anti-spam notifikace (Windows Toast + Linux `notify-send` včetně běhu pod `sudo`/`pkexec`).
- **Single Instance ochrana (Windows + Linux):** přes `QLocalServer` / `QLocalSocket` — opětovné spuštění přenese běžící instanci (i ze System Tray) do popředí.
- **Čistě české názvy všech 25 jazyků bez závorek a zarovnané vlajky:** `Čeština`, `Slovenština`, `Slovinština`, `Angličtina US`, `Angličtina UK`, `Němčina`, `Polština` atd.
- **Kompaktní sestavení:** vyloučením nepotřebných modulů Qt/Python v `HDD smart test.spec` a `installer/build_linux.sh` má výsledný Windows instalátor kolem **31 MB**.

---

## 2. Barevné rozlišení stavu disku

| Stav | Barva | Kritéria |
|---|---|---|
| **Dobrý (Healthy)** | `#22c55e` (Zelená, plný kruh bez fajfky) | Bez kritických chyb, bez přemapovaných/podezřelých sektorů, teplota `< 50 °C` |
| **Pozor (Caution)** | `#f59e0b` (Oranžová) | Reallocated/Pending sektory, nízká životnost SSD (`<= 20 %`), skóre `< 85 %` nebo teplota `>= 50 °C` |
| **Kritický / Špatný (Bad)** | `#ef4444` (Červená) | Kritické S.M.A.R.T. selhání, překročený práh atributu, skóre `< 50 %` nebo teplota `>= 70 °C` |
| **Neznámý (Unknown)** | `#64748b` (Šedá) | S.M.A.R.T. nedostupný (např. USB bridge bez SAT podpory, virtuální svazek Storage Spaces) |

---

## 3. Čitelné názvy disků, RAID pole a souborové systémy

- **Obchodní názvy (`format_friendly_drive_name`):** `ST18000NM000J-2TV103` → `Seagate Exos X18 18TB`, `TOSHIBA MG09ACA18TE` → `Toshiba MG09 18TB`, `WDC WD40EFZX-68AWUN0` → `WD Red Plus 4TB`, `KINGSTON SKC3000S1024G` → `Kingston KC3000 1TB`, `Vi3000 Internal PCIe NVMe M.2 SSD 256GB` → `Verbatim Vi3000 256GB`, `SK hynix BC711 HFM512GD3JX013N` → `SK hynix BC711 512GB`, `KIOXIA-EXCERIA PLUS G3 SSD` → `Kioxia Exceria Plus G3 1TB`. Přesný nezkrácený kód modelu i cesta zařízení (`/dev/nvme0n1`) jsou v kontextovém menu pravého tlačítka myši a v panelu *Podrobné technické informace*.
- **Windows RAID & LDM:** `win_disk_api.py` a `disk_enum.py` detekují Storage Spaces (Mirror/Parity/Simple) i dynamické disky LDM (`MbrType=66` / LDM GPT GUID + čtecí `diskpart list volume`) a zobrazují např. `Windows RAID 1 (NTFS)` spolu s tabulkou oddílů (`GPT`/`MBR`).
- **Linux mdadm & LVM:** `lsblk -J` (včetně `PTTYPE,LABEL`) + `blkid` + `/proc/mounts` detekují `Linux mdadm RAID 1 (ext4)`, `Linux mdadm RAID`, `Linux LVM (XFS)` i standardní souborové systémy (`ext4`, `Btrfs`, `XFS`, `ZFS`, `swap`, `FAT32`, `NTFS`, `exFAT`, `RAW / Neformátováno`).

---

## 4. Monitoring na pozadí, System Tray, autostart, notifikace a Single Instance

- **System Tray:** dynamická ikona dle nejhoršího stavu, menu (*Otevřít*, *Zkontrolovat nyní*, *Ukončit*), bezpečná kontrola `QSystemTrayIcon.isSystemTrayAvailable()` na Linuxu.
- **Autostart (`autostart.py`):**
  - Windows: Plánovač úloh (`HDDSmartTestAutostart`, `/SC ONLOGON /RL HIGHEST`) s fallbackem na `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
  - Linux: `~/.config/autostart/hdd-smart-test.desktop` (s určením skutečného uživatele i pod `sudo`/`pkexec`).
- **Notifikace (`notifier.py`):** detekce zhoršení zdraví i překročení prahové teploty (výchozí 55 °C), 15min anti-spam cooldown + 3 °C hystereze, zápis do `logs/hdd_smart_test.log`, doručení přes Windows Toast nebo Linux `notify-send` (včetně D-Bus sezení pod `sudo`/`pkexec`).
- **Single Instance (`single_instance.py`):** `QLocalServer` / `QLocalSocket` napříč Windows i Linuxem.

---

## 5. Lokalizace (25 jazyků) a konfigurace

Všech 25 jazyků má čisté české názvy bez závorek (`Angličtina US` na 1. pozici, `Čeština`, `Slovenština`, `Slovinština`, `Angličtina UK`, `Bulharština`, `Dánština`, `Estonština`, `Finština`, `Francouzština`, `Chorvatština`, `Irština`, `Italština`, `Litevština`, `Lotyština`, `Maďarština`, `Maltština`, `Němčina`, `Nizozemština`, `Polština`, `Portugalština`, `Rumunština`, `Řečtina`, `Španělština`, `Švédština`) a jednotně zarovnané vlajky. Při prvním spuštění se jazyk automaticky vybere podle systému a státu (fallback `en-US`) a výchozí motiv je tmavý (`dark`).

Konfigurace (`config.json`):
- Windows: `%APPDATA%\HDD smart test\config.json`
- Linux: `~/.config/hdd-smart-test/config.json`

---

## 6. Struktura distribuční složky, sestavení a testy

```text
HDD smart test/
├── 01_Windows/              # HDDSmartTest-Setup-3.3.4.exe + .sha256
├── 02_Linux/                # hdd-smart-test-3.3.4-linux.tar.gz + .sha256
├── 03_Podklady_a_licence/   # LICENSE, qrcode.png a Soubory_a_zdroje/
├── 04_Zalohy_verzi/         # Archiv starších verzí (3.3.3, 3.3.2, ...)
└── DOKUMENTACE.html         # Kompletní HTML dokumentace
```

```powershell
# Kompletní jednotkové testy (Windows i mockované Linux větve)
pytest -v

# Sestavení Windows .exe + Inno Setup instalátoru (včetně volitelného -DistDir pro distribuční složku)
.\installer\build_windows.ps1
# nebo přímo do distribuční složky (uloží do 01_Windows/ a zálohy do 04_Zalohy_verzi/):
.\installer\build_windows.ps1 -DistDir "C:\Cesta\k\distribuci\HDD smart test"
```

Linux instalace (Fedora, Linux Mint, Ubuntu, Debian, Arch):
1. Rozbalte archiv `02_Linux/hdd-smart-test-3.3.4-linux.tar.gz` (návod v kořenu: `JAK_NAINSTALOVAT.txt` / `HOW_TO_INSTALL.txt`).
2. Spusťte dvojklikem `INSTALOVAT.desktop` (otevře terminál, provede `./install-linux.sh` a počká na Enter) nebo v terminálu `./install-linux.sh`.
3. Spusťte **HDD Smart Test** z nabídky aplikací.

```bash
# Univerzální instalátor z terminálu (Fedora, Linux Mint, Ubuntu, Debian, Arch, openSUSE)
./install-linux.sh

# Sestavení Linux archivu (.tar.gz s INSTALOVAT.desktop + návody), binárky a .deb / .rpm balíčků
bash installer/build_linux.sh
```

---

## 7. Autorská práva a výhradní licence

**Copyright (c) 2026 Jiří Bouda (Pilot Company). All Rights Reserved.**  
Podrobné právní znění viz [LICENSE](LICENSE).
