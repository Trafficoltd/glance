# Glance — website and releases

This repository hosts the public Glance website (GitHub Pages) and the
downloadable release builds.

- Website: https://trafficoltd.github.io/glance/
- Downloads: https://github.com/Trafficoltd/glance/releases/latest
- Privacy policy: https://trafficoltd.github.io/glance/privacy/

The application source code is not public.

## What Glance is

A free macOS teleprompter that puts your script next to the camera lens so you
can speak naturally and keep eye contact. Voice-controlled scrolling with
on-device speech recognition, a glance at your calendar and music, and an
overlay that hides itself while a known screen-sharing app is in front.

No account, no subscription, no telemetry, no network access: the app ships
without the `network.client` entitlement.

## Install

1. Download `Glance-1.1.2.dmg` from
   [Releases](https://github.com/Trafficoltd/glance/releases/latest).
2. Open the DMG and drag `Glance.app` to `Applications`.
3. Launch it. macOS blocks the first launch because the build is not notarized
   yet — click **Open Anyway** (or System Settings → Privacy & Security →
   Open Anyway) and launch again.
4. Allow microphone and speech recognition. Voice control needs both.

Requirements: macOS 14.0 (Sonoma) or later, Apple Silicon Mac.

## Structure

| Path | Contents |
| --- | --- |
| `index.html`, `features.html`, `how-it-works.html`, `faq.html` | marketing pages |
| `privacy/` | privacy policy |
| `icons/`, `wallpaper.avif`, `og-image.png` | page assets |
| `robots.txt`, `sitemap.xml` | crawler metadata |

Pages are static: no build step, no JavaScript framework. Language switcher
(EN/RU) runs client-side.

---

## По-русски

Здесь живут публичный сайт Glance и сборки для скачивания. Исходный код
приложения закрыт.

Glance — бесплатный телепромптер для macOS: сценарий рядом с объективом
камеры, прокрутка голосом с распознаванием на устройстве, календарь и музыка
одним взглядом. Без аккаунта, подписки, телеметрии и сетевого доступа.

Установка: скачайте `Glance-1.1.2.dmg` из Releases, перетащите в Applications,
при первом запуске нажмите **«Все равно открыть»**, разрешите микрофон и
распознавание речи. Требуется macOS 14.0 (Sonoma) или новее и Apple Silicon.

© 2026 Trafficol Ltd
