# Amazfit Bip 6 — Watch Face Developer Guide

A practical, no-nonsense guide to building **custom watch faces for the Amazfit Bip 6** (Zepp OS), based on real problems solved the hard way. If you hit a black screen, missing sensor data, or "device not detected" — this is for you.

> The official docs are thin and several key facts (native screen names, weather codes, language indices) are **not publicly documented**. This guide collects them so you don't have to reverse-engineer everything yourself.

---

## TL;DR — Bip 6 key facts

| Fact | Value |
|------|-------|
| Codename | **Pamir** (model A2435) |
| Screen | **390 × 450 px**, `square` |
| `deviceSource` | **9765120** (Pamir), **9765121** (PamirW), **10158337** (PamirW64) |
| API level | 4.2 (but use **apiVersion 1.0** for the classic global API — see below) |

---

## 1. Setup (Zeus CLI)

Install the official tool globally (easiest):

```bash
npm install -g @zeppos/zeus-cli
zeus -v
```

**Gotcha — local install breaks:** if you install it as a *local* dependency you may get `Cannot find module 'zeppos-app-utils'`. The fix is a symlink:

```bash
ln -s @zeppos/zeus-cli/private-modules/zeppos-app-utils node_modules/zeppos-app-utils
```

Use `zeus preview` to push a dev build to the watch (via QR + Zepp app developer mode), and `zeus build` to produce the installable `.zab`.

> Find the Bip 6 `deviceSource` yourself: after any `zeus` command updates the device cache, it lives in `~/.zepp/.zeus_devices` (JSON). Search for `"Bip 6"`.

---

## 2. The black screen problem ⬛ (most common!)

If your watch face shows the **preview in the list but is totally black when selected**, two things are usually missing:

### a) Wrong `apiVersion`
The classic **global** API (`hmUI`, `hmSensor`, `WatchFace`, `hmApp`) only works with a low `apiVersion`. With `4.0.0` the module crashes silently → black screen. Use:

```json
"runtime": { "apiVersion": { "compatible": "1.0.0", "target": "1.0.1", "minVersion": "1.0.0" } }
```

(If you prefer the modern `@zos/*` modular API, that's a different setup — but the global API is simpler and well supported.)

### b) Missing `shared/` polyfill
You must import the device polyfill, or the JS runtime never initializes. Copy the `shared/` folder from the Zeus CLI watch face template and import it:

```js
// app.js
import './shared/device-polyfill';
```
```js
// watchface/<target>/index.js  (first line)
import '../../shared/device-polyfill';
```

**Debug tip:** add a plain `TEXT` widget with a fixed string. If even that doesn't show, `build()` is crashing before drawing → it's structural (a/b above), not your layout.

---

## 3. Project structure (`configVersion: v3`)

`zeus create` is interactive (arrow keys) and can't be driven by flags in a non-TTY shell, so you may need to write `app.json` by hand:

```json
{
  "configVersion": "v3",
  "app": { "appId": 1000001, "appName": "My Face", "appType": "watchface",
           "version": { "code": 1, "name": "1.0.0" }, "vender": "you",
           "description": "...", "icon": "images/preview.png" },
  "permissions": ["device:os.bg_service", "data:user.hr", "data:user.step"],
  "runtime": { "apiVersion": { "compatible": "1.0.0", "target": "1.0.1", "minVersion": "1.0.0" } },
  "targets": {
    "bip-6": {
      "module": { "watchface": { "path": "watchface/bip-6/index", "main": 1 } },
      "platforms": [
        { "name": "Amazfit Bip 6", "deviceSource": 9765120 },
        { "name": "Amazfit Bip 6", "deviceSource": 9765121 },
        { "name": "Amazfit Bip 6", "deviceSource": 10158337 }
      ],
      "designWidth": 390
    }
  }
}
```

---

## 4. Dynamic numbers (steps, HR, etc.)

**`TEXT_IMG` updated via `setProperty(MORE/TEXT, ...)` does NOT refresh at runtime** on the watch face. Numbers stay frozen at their initial value.

Two working approaches:

1. **Image-digit groups** — one `IMG` widget per digit position, updated with `setProperty(hmUI.prop.SRC, '<folder>/<digit>.png')` and `VISIBLE`. This is how the official timer template does it.
2. **System data-bound widgets** — for system metrics, the firmware fills/updates them for you (see §5).

---

## 5. Live data (sensors & data-bound widgets)

Sensor values are read via **methods**, not properties:

```js
const step = hmSensor.createSensor(hmSensor.id.STEP);
step.getCurrent();           // NOT step.current
const hr = hmSensor.createSensor(hmSensor.id.HEART_RATE);
hr.getLast();                // NOT hr.last
```

Even better, **data-bound widgets** auto-update without any sensor code:

```js
hmUI.createWidget(hmUI.widget.TEXT_IMG, {
  x, y, font_array: digitPngs, type: hmUI.data_type.HEART,   // live heart rate
});
```

Useful `hmUI.data_type` values: `HEART`, `STEP`, `CAL`, `DISTANCE`, `WEATHER_CURRENT`, `WEATHER_HIGH`, `WEATHER_LOW`, `SUN_RISE`, `SUN_SET`, `SUN_CURRENT`.

**Weather/sunrise data:** `hmSensor.createSensor(hmSensor.id.WEATHER).getForecastWeather()` returns:
- `cityName`
- `forecastData.data[i]` → `{ high, low, index }`  *(index = day, NOT a weather code)*
- `tideData.data[i].sunrise.{hour,minute}` and `.sunset.{hour,minute}`  ← **this is where sunrise/sunset lives**

---

## 6. Native app shortcuts (tappable tiles)

Watch face tiles **can** be tappable on the Bip 6. Use a `BUTTON` with `click_func`, then open a native screen:

```js
hmApp.startApp({ appid: 1, url: 'activityAppScreen', native: true });
```

**Confirmed native screen URLs (Bip 6):**

| Tile | `url` |
|------|-------|
| Activity / Steps | `activityAppScreen` |
| Heart rate | `heart_app_Screen` |
| Weather | `WeatherScreen` |
| Sunrise / Sunset | `TideScreen` |

These names are **not officially published**. A great source of more of them is the open-source watch-face editor by **SashaCX75** (`Watch-face-editor-for-Amazfit-watch-on-ZeppOS`, file `ControlLibrary/Properties/ButtonFunctions.resx`) and **melianmiko**'s projects.

---

## 7. Dynamic weather icon ☀️🌧️

The current weather **condition code is NOT readable** from `getForecastWeather()`. The trick is an **`IMG_LEVEL` data-bound widget**: you give it an array of icons and the firmware picks one by the current condition.

```js
hmUI.createWidget(hmUI.widget.IMG_LEVEL, {
  x, y,
  image_array: WEATHER_ICONS,        // index = Huami weather code (1..29)
  image_length: WEATHER_ICONS.length,
  type: hmUI.data_type.WEATHER_CURRENT,
  show_level: hmUI.show_level.ONLY_NORMAL,
});
```

`image_array[0]` corresponds to code **1**. Huami weather codes (1–29), grouped:

| Codes | Condition |
|-------|-----------|
| 1 | Sunny / Clear |
| 2, 3, 19, 21 | Cloudy / Overcast / Fog / Sand |
| 4, 8–13, 20, 22–26 | Rain (light → heavy) |
| 5, 6 | Thunderstorm |
| 7, 14–18, 27–29 | Snow / Sleet |

So you only need ~5 icons; map each code index to the right one.

---

## 8. Day of week in the system language 🌍

Read the language with `hmSetting.getLanguage()` — it returns an **index** into this table:

```
0 zh-CN  1 zh-TW  2 en-US  3 es-ES  4 ru-RU  5 ko-KR  6 fr-FR  7 de-DE
8 id-ID  9 pl-PL 10 it-IT 11 ja-JP 12 th-TH 13 ar-EG 14 vi-VN 15 pt-PT
16 nl-NL 17 tr-TR 18 uk-UA 19 iw-IL 20 pt-BR 21 ro-RO 22 cs-CZ 23 el-GR
24 sr-RS 25 ca-ES 26 fi-FI 27 nb-NO 28 da-DK 29 sv-SE 30 hu-HU 31 ms-MY
32 sk-SK 33 hi-IN
```

If you draw the day with a custom (Latin) dot font, pick the abbreviation set by index, and **fall back to English (2)** for non-Latin languages (Chinese, Cyrillic, Arabic, etc.) which a Latin font can't render.

---

## 9. Publishing to the Zepp store

1. Go to **[console.zepp.com](https://console.zepp.com)** → *Application Services → Watchface*, create a watch face entry → you get an **appId**.
2. **The `appId` in your `app.json` MUST match the appId of that console entry**, otherwise the upload won't even detect the device. Update `app.json`, rebuild the `.zab`.
3. Upload the `.zab` (supported devices auto-fill), add name, category, languages, and a **preview image** (PNG **390×450**, < 1 MB, non-AOD).
4. **Submit for Approval** → review takes ~1–5 working days.
5. Avoid trademarks (brand names) in the store name/description or the review will bounce it.

---

## Credits

Compiled from real trial-and-error building a Nothing-style dot-matrix watch face for the Bip 6. Native-screen names cross-referenced from the open-source projects of **SashaCX75** and **melianmiko** — thanks to them and the Zepp OS community.

Contributions welcome — open a PR with anything you discover (more native screen URLs, weather code edge cases, other device sources).
