# KUBOOM — Reverse Engineering & Private Dev Server

Research and tooling for KUBOOM (`com.Nobodyshot.kuboom`), a Unity IL2CPP mobile FPS by Nobodyshot. This repository documents decompilation artifacts, IL2CPP analysis, and a private test stack, that runs isolated from production servers and live players.

> Disclaimer: This project is for educational and private testing only. KUBOOM is a commercial game, all trademarks belong to their owners. Do not distribute modified APKs publicly or connect test builds to production infrastructure.

---



## Game versions covered

| Version | Engine | ABI | Package | Notes |
|---------|--------|-----|---------|-------|
| 1.4 | Unity 5.6.5f1 | armeabi-v7a And x86| `com.Nobodyshot.kuboom`  |
| 3.01 | Unity 2021.3.x | arm64-v8a | `com.Nobodyshot.kuboom` |




## Building a 3.01 arm64 DEV APK

### Prerequisites

- Python 3.10+
- Java (for apktool)
- Android SDK build-tools (`zipalign`, `apksigner`)
- apktool 2.12.x JAR



## By ENDUP
