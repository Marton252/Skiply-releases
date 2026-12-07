# Skiply — BME jelenlét- és hiányzáskövető

[![Legfrissebb kiadás](https://img.shields.io/github/v/release/Marton252/Skiply-releases?label=Legfrissebb%20verzi%C3%B3&color=2563EB&style=flat-square)](https://github.com/Marton252/Skiply-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-16A34A?style=flat-square)](#let%C3%B6lt%C3%A9s-%C3%A9s-telep%C3%ADt%C3%A9s)
[![Offline](https://img.shields.io/badge/100%25-Offline%20%26%20Priv%C3%A1t-7C3AED?style=flat-square)](#adatv%C3%A9delem)

> [English version below](#english)

A **Skiply** egy 100%-ban offline, fiók nélküli jelenlét- és hiányzáskövető alkalmazás **BME-s hallgatóknak** (Androidra és iOS-re). Automatikusan felismeri a Neptunos órarended tárgyait és termeit, számolja a hiányzási kereteidet, és opcionálisan GPS / `eduroam` segítségével magától leigazolja, hogy ott voltál az órán.

---

## Letöltés és telepítés

👉 **[Legfrissebb verzió letöltése (Releases)](https://github.com/Marton252/Skiply-releases/releases/latest)**

### Android (`.apk`)
1. Nyisd meg a [legfrissebb kiadást](https://github.com/Marton252/Skiply-releases/releases/latest), és töltsd le a `skiply-x.y.z-bN.apk` fájlt.
2. Nyisd meg a letöltött `.apk`-t a telefonodon. Ha az Android kéri, engedélyezd az **ismeretlen alkalmazások telepítését** a böngésződnek vagy fájlkezelődnek.
3. A későbbi frissítésekről a Skiply **magától szól** (az új verziók és gyorsjavítások egyetlen koppintással telepíthetők az alkalmazáson belül).
4. *(Tipp a megbízható háttérkövetéshez)*: ha használod az automata vagy okos GPS-ellenőrzést, a **Beállítások** tetején megjelenő kártyáról érdemes kikapcsolni az akkukímélő korlátozást a Skiplyhez.

### iOS (`.ipa` — AltStore / SideStore / Sideloadly)
1. Töltsd le a `skiply-x.y.z-bN-unsigned.ipa` fájlt a [legfrissebb kiadásból](https://github.com/Marton252/Skiply-releases/releases/latest).
2. Telepítsd a készülékedre **AltStore**, **SideStore** vagy **Sideloadly** segítségével.
3. Az alkalmazás iOS-en is jelzi megnyitáskor, ha új kiadás érhető el, és közvetlenül ide irányít a letöltéshez.

---

## Főbb funkciók

- **Egyszerű órarend-import:**
  - **Eszköznaptár (Google / Apple):** egyszerre **több naptárat** is kijelölhetsz egy importáláson belül.
  - **`.ics` fájl vagy `.ics` / `webcal://` link:** automatikus napi háttérfrissítéssel.
  - Automatikusan kiszűri a ZH-kat és személyes eseményeket, felismeri az óratípusokat (`Előadás`, `Gyakorlat`, `Labor`) és a BME-s épületeket (`Q`, `I`, `E`, `K`, `KF`, `R`, `St` stb.).
- **Rugalmas jelenléti szabályok:**
  - **Globális alapértelmezett követelmény** a Beállításokban (alapból **70% minimum jelenlét**), amit tárgyanként bármikor átállíthatsz (minimum %, maximum hiányzás vagy nem követett).
  - Jelenlét, hiányzás, pótlás és elmaradt óra követése, plusz saját egyedi események az órarendben.
- **Okos BME campus-követés (opcionális):**
  - Óra közbeni GPS-ellenőrzés (épület- vagy campus-pontossággal) és `eduroam` Wi-Fi kiegészítés, iOS-en natív CoreLocation geofencing.
  - **1-gombos értesítések** (*Ott voltam / Hiányoztam / Elmaradt*), amikkel az app megnyitása nélkül is rögzítheted a jelenlétet.
- **Átméretezhető Android kezdőképernyő-widget:** Material You stílusú widget a következő óráddal és a legfontosabb hiányzási keretekkel.
- **Natív élmény Androidon és iOS-en:** Material 3 / Material You Androidon, Cupertino iOS-en, ujjhúzós alsó navigációval, haptikus visszajelzéssel és teljes magyar/angol felülettel.
- **Titkosított biztonsági mentés:** Egy kattintással exportálható és visszaállítható, AES-256-GCM titkosítású `.skiply` mentés.

---

## Adatvédelem

- **Nincs regisztráció, nincs felhős fiók:** az órarended, tárgyad és jelenléti naplód kizárólag a saját telefonodon (helyi SQLite adatbázisban) tárolódik.
- **Helyadatok csak helyben:** a GPS-koordinátákat és Wi-Fi adatokat a Skiply soha nem küldi el sehova — csak a helyi épület-egyezés eldöntésére használja.
- **Kikapcsolható anonim hibajelentés:** a Beállításokban bármikor kikapcsolható; a naplókból minden személyes adat (GPS, e-mail, Wi-Fi SSID, privát `.ics` token) automatikusan törlésre kerül.

---

## Gyakori kérdések (GYIK)

<details>
<summary><strong>Hogyan importáljam a Neptunos órarendemet?</strong></summary>

A legegyszerűbb, ha a Neptunban exportált `.ics` fájlt vagy a Google/Apple naptáradba szinkronizált órarendet választod ki a bevezető varázslóban (vagy később a *Beállítások → Naptárforrások* alatt). Egyszerre több naptárat is bepipálhatsz (pl. külön órarend + külön labor naptár).
</details>

<details>
<summary><strong>Át tudom állítani az alapértelmezett 70%-os követelményt?</strong></summary>

Igen! A *Beállítások → Követés → Alapértelmezett követelmény* menüpontban beállíthatsz bármilyen százalékot vagy fix max. hiányzásszámot, megadhatod, hogy az előadásokra is vonatkozzon-e, és akár egy gombnyomással a már meglévő követett tárgyaidra is alkalmazhatod.
</details>

<details>
<summary><strong>Hibát találtam vagy ötletem van — hol jelezhetem?</strong></summary>

Közvetlenül az alkalmazáson belül a *Beállítások → Hiba jelentése / visszajelzés* menüpontban, vagy itt GitHubon.
</details>

---

<a id="english"></a>

## English

**Skiply** is an offline-first, account-free university attendance and absence tracker built for **Budapest University of Technology and Economics (BME)** students on **Android** and **iOS**.

### Download & Install
- **Latest Release:** [github.com/Marton252/Skiply-releases/releases/latest](https://github.com/Marton252/Skiply-releases/releases/latest)
- **Android:** Download `skiply-x.y.z-bN.apk`, allow installing from your browser/file manager if prompted, and install. Future updates and quick patches are delivered automatically in-app.
- **iOS:** Download `skiply-x.y.z-bN-unsigned.ipa` and sideload via **AltStore**, **SideStore**, or **Sideloadly**.

### Highlights
- **Multi-source calendar import:** Multi-select device calendars, `.ics` files, or `.ics` / `webcal://` URL subscriptions (auto-refreshing every 24h) with automatic BME Neptun course/room parsing and exam/personal event filtering.
- **Flexible attendance tracking:** Configurable global default rule (**70% minimum attendance** by default), per-course percentage or max-absence rules, semester rollover, stats, and custom timetable events.
- **Smart BME campus checks:** Optional GPS building/campus checks, `eduroam` Wi-Fi fallback, native iOS geofencing, 1-tap interactive notifications, and a resizable Android Material You home screen widget.
- **Private & offline:** 100% local storage on your device, AES-256-GCM encrypted `.skiply` backups, PII-redacted opt-in crash reports, and full Hungarian & English UI.
