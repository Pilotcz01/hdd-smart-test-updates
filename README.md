# HDD SMART Test

[![Aktuální verze](https://img.shields.io/github/v/release/Pilotcz01/hdd-smart-test-updates?color=%232563EB&label=Aktu%C3%A1ln%C3%AD%20verze&style=for-the-badge)](https://github.com/Pilotcz01/hdd-smart-test-updates/releases/latest)
[![Celkem stažení](https://img.shields.io/github/downloads/Pilotcz01/hdd-smart-test-updates/total?color=%2322C55E&label=Celkem%20sta%C5%BEen%C3%AD&style=for-the-badge)](https://github.com/Pilotcz01/hdd-smart-test-updates/releases)
![Platformy](https://img.shields.io/badge/Platformy-Windows%20%7C%20Linux-1E293B?style=for-the-badge)
[![Licence](https://img.shields.io/badge/Licence-All%20Rights%20Reserved-64748B?style=for-the-badge)](LICENSE)

Profesionální nástroj pro **S.M.A.R.T. diagnostiku**, **real-time monitoring zdraví disků**, **správu oddílů** a **1:1 klonování systému** pro **Windows** a **Linux**.  
Přehledné barevné indikátory zdraví, testy výkonu i povrchu, detekce RAID polí a okamžité přepínání disků v jednom čistém rozhraní se světlým i tmavým motivem.

![HDD SMART Test v3.3.4 — Hlavní okno aplikace (S.M.A.R.T. diagnostika)](docs/Snímek%20obrazovky%202026-11-29%20170527.png)

*Hlavní okno aplikace (verze v3.3.4) — přehled stavu všech disků, živý graf teploty a tabulka S.M.A.R.T. atributů.*

![HDD SMART Test v3.3.4 — Kontextové menu pravého tlačítka s detailními raw informacemi o firmwaru disku](docs/Snímek%20obrazovky%202026-11-29%20170540.png)

*Kontextové menu pravého tlačítka myši na kartě disku — přesný raw kód modelu z firmwaru, sériové číslo (S/N), cesta zařízení a rychlé kopírování do schránky.*

<details>
<summary><strong>Další náhledy aplikace (Světlý režim, Benchmark, Test povrchu, Správa oddílů, 25 jazyků…)</strong></summary>

<br />

**Světlý režim (Light Theme — novinka v3.3.0)**  
![HDD SMART Test v3.3.0 — Světlý režim](docs/Snímek%20obrazovky%202026-11-29%20170727.png)

**Správa oddílů, 1:1 klonování (VSS) a Data Wiper**  
![HDD SMART Test v3.3.0 — Správa oddílů a 1:1 klonování](docs/Snímek%20obrazovky%202026-11-29%20170632.png)

**Test povrchu (mapa zdraví sektorů 40 × 25 bloků)**  
![HDD SMART Test v3.3.0 — Test povrchu](docs/Snímek%20obrazovky%202026-11-29%20170614.png)

**Benchmark výkonu (SEQ1M / RND4K / IOPS / P99)**  
![HDD SMART Test v3.3.0 — Benchmark](docs/Snímek%20obrazovky%202026-11-29%20170549.png)

**Údržba a záchrana**  
![HDD SMART Test v3.3.0 — Údržba a záchrana](docs/Snímek%20obrazovky%202026-11-29%20170623.png)

**Servis a export reportů (HTML / CSV / JSON)**  
![HDD SMART Test v3.3.0 — Servis a reporty](docs/Snímek%20obrazovky%202026-11-29%20170642.png)

**Lokalizace do 25 jazyků s vlajkami**  
![HDD SMART Test v3.3.0 — Výběr z 25 jazyků](docs/Snímek%20obrazovky%202026-11-29%20170702.png)

**Nastavení monitoringu na pozadí a System Tray**  
<img src="docs/Snímek%20obrazovky%202026-11-29%20170713.png" alt="HDD SMART Test v3.3.0 — Nastavení aplikace" width="60%" />

</details>

---

## Quick Start

> **HDD SMART Test musí být spuštěn jako Správce (Administrator / root)**, protože vyžaduje přímý přístup k S.M.A.R.T. datům disků, fyzickým sektorům, správě oddílů a 1:1 klonování.

### Windows (10 / 11, 64-bit)

1. Stáhněte nejnovější instalátor (`HDDSmartTest-Setup-3.3.4.exe`) nebo aktuální vydání ze stránky [**GitHub Releases**](https://github.com/Pilotcz01/hdd-smart-test-updates/releases/latest).
2. Spusťte stažený soubor a aplikaci jako **Správce (Administrator)** (instalátor i samotná aplikace vyžádají oprávnění UAC automaticky).
3. *(Volitelně)* Ověřte integritu staženého instalátoru podle `.sha256` v PowerShellu:

```powershell
Get-FileHash .\HDDSmartTest-Setup-3.3.4.exe -Algorithm SHA256
```

### Linux (Fedora, Ubuntu, Linux Mint, Debian, Arch, openSUSE)

Stáhněte archiv `hdd-smart-test-3.3.4-linux.tar.gz` z [**GitHub Releases**](https://github.com/Pilotcz01/hdd-smart-test-updates/releases/latest), rozbalte jej a spusťte instalaci i program přes terminál:

```bash
curl -fLO https://github.com/Pilotcz01/hdd-smart-test-updates/releases/download/v3.3.4/hdd-smart-test-3.3.4-linux.tar.gz
tar -xzf hdd-smart-test-3.3.4-linux.tar.gz
cd hdd-smart-test-3.3.4
chmod +x install-linux.sh
./install-linux.sh
sudo -E ~/.local/bin/hdd-smart-test
```

> **Tip pro desktopové prostředí:** Po rozbalení archivu můžete instalaci spustit také dvojklikem na přibalený spouštěč `INSTALOVAT.desktop` (podrobný návod najdete v souboru `JAK_NAINSTALOVAT.txt`).

---

## Hlavní funkce

| Funkce | Popis |
|---|---|
| **S.M.A.R.T. diagnostika & zdraví disku** | Okamžitý přehled stavu všech fyzických disků (HDD, SATA/NVMe SSD, USB, RAID) s čistými barevnými indikátory ve stylu CrystalDiskInfo (`Dobrý`, `Pozor`, `Kritický`, `Neznámý`), živým grafem teploty, monitoringem na pozadí v System Tray a real-time upozorněními na kritické stavy či přehřátí. |
| **Detailní info o firmwaru & raw S.M.A.R.T.** | Kliknutím pravým tlačítkem myši na libovolnou kartu disku zobrazíte přesný nezkrácený kód modelu z firmwaru, sériové číslo (S/N) i cestu zařízení s kopírováním do schránky. Kompletní raw S.M.A.R.T. atributy a technické detaily jsou přehledně dostupné v tabulce a sbalitelném panelu. |
| **1:1 klonování systému & správa oddílů** | Přímé sektorové klonování běžícího systému (VSS na Windows) a kompletní správa oddílů (vytvoření, mazání, změna velikosti, převod MBR/GPT, detekce Windows Storage Spaces / LDM RAID a Linux `mdadm` / `LVM`) bez nutnosti externích nástrojů, včetně bezpečného mazání dat (Data Wiper). |
| **Benchmark, test povrchu & servisní reporty** | Měření výkonu (SEQ1M / RND4K, IOPS, průměrná a P99 odezva), vizuální test povrchu (40 × 25 bloků s tepelnou ochranou) a export servisních protokolů jedním kliknutím do HTML, CSV a JSON. |
| **Automatické aktualizace s bezpečným přepsáním** | Při každém startu proběhne tichá asynchronní kontrola nejnovějšího vydání na GitHubu (`releases/latest`, timeout 5 s, striktní HTTPS / TLS ≥ 1.2 s whitelistem GitHub domén). Při nalezení novější verze se zobrazí viditelná oznamovací lišta s tlačítkem **Aktualizovat nyní** — stažení do unikátní dočasné složky (`tempfile.mkdtemp`), povinné ověření **SHA-256** kontrolního součtu, korektní ukončení běžící instance, tiché bezpečné přepsání s vyčištěným prostředím bez `_PYI_*` a automatické spuštění nové verze. |
| **Multiplatformní běh & moderní rozhraní** | Nativní podpora pro **Windows 10/11** i **Linux** (Fedora, Ubuntu, Linux Mint, Debian, Arch, openSUSE), výchozí **tmavý režim** s přepínačem do světlého motivu, okamžité asynchronní přepínání disků z cache a **25 jazyků** s automatickou detekcí podle OS a státu (fallback `Angličtina US`). |

---

## Dokumentace a zdroje

- [Podrobná dokumentace (DOKUMENTACE.md)](DOKUMENTACE.md) — kompletní uživatelský a technický přehled funkcí verze `v3.3.4`
- [HTML dokumentace (DOKUMENTACE.html)](DOKUMENTACE.html) — plně formátovaná webová příručka pro prohlížeč
- [Přehled změn a vydání (Releases)](https://github.com/Pilotcz01/hdd-smart-test-updates/releases) — stažení aktuální verze `v3.3.4` i starších balíčků
- [Nahlášení chyby (Issues)](https://github.com/Pilotcz01/hdd-smart-test-updates/issues) — hlášení problémů a návrhy nových funkcí

---

## Podpora projektu

- Pokud vám **HDD SMART Test** pomáhá s diagnostikou, klonováním nebo správou disků, udělte prosím repozitáři hvězdičku (⭐)!
- Další vývoj aplikace můžete dobrovolně podpořit přes **PayPal** — stačí naskenovat QR kód v mobilní aplikaci PayPal (nebo fotoaparátem telefonu), případně kliknout na tlačítko níže:

[![Podpořit přes PayPal](https://img.shields.io/badge/Podpo%C5%99it%20p%C5%99es-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/qrcodes/managed/c1e85e0a-1eef-4b56-87be-72ee51580a21)

<a href="https://www.paypal.com/qrcodes/managed/c1e85e0a-1eef-4b56-87be-72ee51580a21">
  <img src="assets/paypal_qr.png" alt="PayPal QR kód pro dobrovolnou podporu projektu HDD SMART Test" width="180" />
</a>

*Děkujeme za podporu nezávislého vývoje!*

### Podporovatelé projektu (Supporters)

Velké poděkování patří všem, kteří podpořili další vývoj projektu **HDD SMART Test** dobrovolným příspěvkem přes **PayPal**.

<!-- supporters -->
- *Seznam podporovatelů bude postupně doplňován podle zaslaných příspěvků.*
<!-- /supporters -->

---

## Přispěvatelé (Contributors)

[![Contributors](https://contrib.rocks/image?repo=Pilotcz01/hdd-smart-test-updates)](https://github.com/Pilotcz01/hdd-smart-test-updates/graphs/contributors)

Děkujeme všem, kteří se podílejí na testování, hlášení chyb a dalším rozvoji tohoto projektu.

---

**Copyright (c) 2026 Jiří Bouda (Pilot Company). All Rights Reserved.**  
Úplné znění licence naleznete v souboru [LICENSE](LICENSE).
