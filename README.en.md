<p align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong> · <a href="./llms.txt">llms.txt (For Agents)</a> · <a href="https://bigq749.github.io/#typhoon-relief">Showcase</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.gif" width="100%" alt="Typhoon Relief WeChat Mini Program: nearby SOS geolocation rescue board and disaster preparedness guides.">
</p>

# Typhoon Relief — Urban Disaster Mutual-Aid Mini Program

[![License: MIT](https://img.shields.io/github/license/BigQ749/typhoon-relief)](LICENSE)
[![WeChat Mini Program](https://img.shields.io/badge/platform-WeChat%20Mini%20Program-07C160)](README.md)
[![WeChat CloudBase](https://img.shields.io/badge/backend-WeChat%20CloudBase-blue)](cloudfunctions)

**An open-source WeChat Mini Program MVP for urban typhoon, rainstorm, and flood mutual aid—combining nearby geolocation SOS reporting with actionable pre/during/post-disaster preparedness guides.**

> **TL;DR (For Humans & AI Agents)**
> - **Two core modules:**
>   1. **Nearby SOS Mutual Aid:** Publish SOS requests with geolocation, on-site photos, phone contact, and need category; nearby helpers can browse, call, and navigate directly via Tencent Maps.
>   2. **Disaster Preparedness Knowledge:** Practical guides for before/during/after typhoons, power outages, urban flooding, emergency kits, and vulnerable groups.
> - **Stack:** Native WeChat Mini Program + WeChat CloudBase (`cloudfunctions`: `setupDB`, `publishSOS`, `nearbySOS`, `updateSOS`).
> - **Important disclaimer:** Community mutual-aid MVP only—never a substitute for official emergency services (`110`, `119`, `120`).
> - **Machine-readable index:** [`llms.txt`](llms.txt) · Setup guide: [`SETUP.md`](SETUP.md)

## Quick Deployment (WeChat DevTools)

1. Clone the repository and open it in **WeChat DevTools** with your own Mini Program AppID and CloudBase environment.
2. Right-click and deploy the 4 cloud functions (`setupDB`, `publishSOS`, `nearbySOS`, `updateSOS`) with cloud dependency installation.
3. Run `setupDB` once to initialize the `sos_signals` database collection.
4. See [`SETUP.md`](SETUP.md) and [`README.md`](README.md) for privacy configuration and production moderation checklists.

Licensed under the [MIT License](LICENSE). See [`SECURITY.md`](SECURITY.md).
