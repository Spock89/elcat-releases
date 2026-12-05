# ELCAT

**[Česky](#česky) · [English](#english)**

---

## Česky

ELCAT je program pro macOS na ovládání radiostanice a digitální provoz.
Vznikl hlavně pro rádia Yaesu a pro SSTV.

### Co umí

- **Ovládání rádia** – kmitočet, mód, VFO A/B, split, filtry, šumová
  omezení, výkon, hlasitost, tón, odskok převaděčů. Vlastní ovladače pro
  Yaesu FTX-1 a FT-817; ostatní rádia přes [Hamlib](https://hamlib.github.io/)
  (kmitočet, mód, PTT, S-metr, VFO, split).
- **SSTV** – příjem i vysílání v běžných módech (Martin, Scottie, Robot,
  PD, Pasokon, Wraase…), automatické rozpoznání módu a značky.
- **APRS** – dekodér paketů, mapa stanic se stopami, zprávy, upozornění
  na stanice v okolí.
- **CW** – dekodér telegrafie.
- **Most pro další programy** – WSJT-X, JTDX, JS8Call, fldigi nebo RUMlog
  ovládají rádio přes ELCAT a dostávají zvuk z vlastního zvukového
  zařízení ELCAT. Bez dalších virtuálních kabelů.
- **Rádio na dálku** – ovládání i zvuk po síti, chráněné heslem. Na
  straně rádia stačí Mac s ELCAT, nebo malá **stanice na Raspberry Pi**.
- **Ladění antény** tunerem rádia, ověření PSV.
- **Panel podle sebe** – plovoucí panely, které jde skrýt, posunout
  a uspořádat.

### Stanice u rádia (Raspberry Pi)

Malý počítač u rádia (stačí Raspberry Pi Zero 2 W s DietPi nebo
Raspberry Pi OS) drží spojení s rádiem a ELCAT se k němu připojí odkudkoli
– doma po síti, venku přes VPN (např. Tailscale).

- ovládání rádia a zvuk pro několik klientů najednou,
- vlastní dekódování SSTV a APRS podle nastavených kmitočtů, webová
  stránka s galerií obrázků a mapou stanic,
- nastavení z ELCAT nebo z webu, samočinné vyhledání rádia,
- automatické aktualizace (v noci, nikdy během vysílání).

Instalace jedním příkazem na Pi:

```
curl -fsSL https://github.com/Spock89/elcat-releases/releases/download/stanice/instalovat-stanice.sh | sudo bash
```

### Home Assistant

Integrace [ELCAT pro Home Assistant](https://github.com/Spock89/elcat-ha)
přidá ze stanice SSTV obrázky, APRS stanice na mapě, stav stanice
a zprávy (třeba do Telegramu, SSTV i s obrázkem).

### Instalace

1. Stáhněte `.zip` z [nejnovějšího vydání](https://github.com/Spock89/elcat-releases/releases/latest).
2. Rozbalte a přesuňte ELCAT do složky Aplikace.
3. Při prvním spuštění: Nastavení systému → Soukromí a zabezpečení →
   **Přesto otevřít** (aplikace není podepsaná u Applu).

Další verze ELCAT nabídne sám a nainstaluje je jedním kliknutím.

**Požadavky:** macOS 13 nebo novější, Intel i Apple Silicon.
Pro rádia přes Hamlib: `brew install hamlib`.

---

## English

ELCAT is a macOS app for radio control and digital modes, built mainly
for Yaesu radios and SSTV. The user interface is in Czech.

### Features

- **Radio control** – frequency, mode, VFO A/B, split, filters, noise
  reduction, power, volume, tones, repeater shift. Native drivers for the
  Yaesu FTX-1 and FT-817; other radios via [Hamlib](https://hamlib.github.io/)
  (frequency, mode, PTT, S-meter, VFO, split).
- **SSTV** – receive and transmit in common modes (Martin, Scottie, Robot,
  PD, Pasokon, Wraase…), automatic mode and callsign detection.
- **APRS** – packet decoder, station map with tracks, messages, alerts
  for nearby stations.
- **CW** – Morse decoder.
- **Bridge for other programs** – WSJT-X, JTDX, JS8Call, fldigi or RUMlog
  control the radio through ELCAT and get audio from ELCAT's own audio
  device. No extra virtual cables.
- **Remote operation** – control and audio over the network, password
  protected. At the radio you need either a Mac running ELCAT or a small
  **Raspberry Pi station**.
- **Antenna tuning** with the radio's tuner and SWR check.
- **Your own layout** – floating panels you can hide, move and arrange.

### Station at the radio (Raspberry Pi)

A small computer next to the radio (a Raspberry Pi Zero 2 W with DietPi
or Raspberry Pi OS is enough) keeps the connection to the radio, and ELCAT
connects to it from anywhere – at home over the LAN, away over a VPN
(e.g. Tailscale).

- radio control and audio for several clients at once,
- its own SSTV and APRS decoding on configured frequencies, a web page
  with an image gallery and a station map,
- settings from ELCAT or the web page, automatic radio detection,
- automatic updates (at night, never while transmitting).

One-line install on the Pi:

```
curl -fsSL https://github.com/Spock89/elcat-releases/releases/download/stanice/instalovat-stanice.sh | sudo bash
```

### Home Assistant

The [ELCAT integration for Home Assistant](https://github.com/Spock89/elcat-ha)
brings SSTV images, APRS stations on the map, station status and
notifications (e.g. to Telegram, SSTV including the picture).

### Installation

1. Download the `.zip` from the [latest release](https://github.com/Spock89/elcat-releases/releases/latest).
2. Unzip and move ELCAT to the Applications folder.
3. On first launch: System Settings → Privacy & Security →
   **Open Anyway** (the app is not notarized by Apple).

ELCAT offers new versions by itself and installs them with one click.

**Requirements:** macOS 13 or later, Intel or Apple Silicon.
For radios via Hamlib: `brew install hamlib`.
