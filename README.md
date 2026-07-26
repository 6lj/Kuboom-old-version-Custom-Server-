# KUBOOM — Reverse Engineering & Private Dev Server

Research and tooling for KUBOOM (`com.Nobodyshot.kuboom`), a Unity IL2CPP mobile FPS by Nobodyshot. This repository documents decompilation artifacts, IL2CPP analysis, and a private test stack, that runs isolated from production servers and live players.

> Disclaimer: This project is for educational and private testing only. KUBOOM is a commercial game, all trademarks belong to their owners. Do not distribute modified APKs publicly or connect test builds to production infrastructure.

---



## Game versions covered

| Version | Engine | ABI | Package | links Download |
|---------|--------|-----|---------|-------|
| 1.4 | Unity 5.6.5f1 | armeabi-v7a And x86| `com.Nobodyshot.kuboom` | [KUBOOM-1.4-DEV-armeabi-v7a-1.0.1.apk](https://drive.google.com/file/d/1yRpDzkkV76W2_VtF9Vt71jwzbKLKMjV7/view?usp=drive_link)  |
| 3.01 | Unity 2021.3.x | arm64-v8a | `com.Nobodyshot.kuboom` | [KUBOOM-1.4-DEV-x86.apk](https://drive.google.com/file/d/1cCQDN8_EO2dSNJdBvg9V7X4Q31oVQtLu/view?usp=drive_link) |




## Building a 3.01 arm64 DEV APK

### Prerequisites

- Python 3.10+
- Java (for apktool)
- Android SDK build-tools (`zipalign`, `apksigner`)
- apktool 2.12.x JAR



## By ENDUP
