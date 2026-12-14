# RIFT Browser — Third-Party Notices & Credits

> **Created by CipherVoid** · last updated: 2026-12-14

RIFT Browser is built on, and/or redistributes, the third-party components listed below.
Each component remains the property of its authors and is governed by its **own license and copyright**.

Components marked **“downloaded on demand”** are fetched at runtime from their original source and are **not** redistributed inside RIFT’s installer; they are listed here for transparency and attribution.

> RIFT Browser itself and its own source code are **proprietary software — © CipherVoid, all rights reserved** (see `NOTICE.txt`).

---

## ⚙️ Runtime & Framework

| Component | License | Source |
|---|---|---|
| .NET Runtime (Microsoft) | MIT | <https://github.com/dotnet/runtime> |
| Microsoft Edge WebView2 Runtime | Microsoft Software License Terms (redistributable) | <https://developer.microsoft.com/microsoft-edge/webview2/> |

## 📦 Libraries (NuGet)

| Component | License | Source |
|---|---|---|
| Microsoft.Web.WebView2 | Microsoft (proprietary, redistributable) | <https://www.nuget.org/packages/Microsoft.Web.WebView2> |
| BouncyCastle.Cryptography | MIT | <https://www.bouncycastle.org/> |
| Konscious.Security.Cryptography.Argon2 | MIT | <https://github.com/kmaragon/Konscious.Security.Cryptography> |
| NetSparkleUpdater (SparkleUpdater + UI.WinForms.NetCore) | MIT | <https://github.com/NetSparkleUpdater/NetSparkle> |
| LLamaSharp + LLamaSharp.Backend.Cpu (bindings for **llama.cpp**, MIT) | MIT | <https://github.com/SciSharp/LLamaSharp> · <https://github.com/ggml-org/llama.cpp> |
| **LibreHardwareMonitorLib** | **MPL-2.0** | <https://github.com/LibreHardwareMonitor/LibreHardwareMonitor> |
| BergamotTranslatorSharp (wraps **Bergamot**, MPL-2.0 & **Marian-NMT**, MIT) | MPL-2.0 / MIT | <https://github.com/browsermt/bergamot-translator> · <https://github.com/marian-nmt/marian> |

## 🌐 Network / VPN — bundled, **unmodified** binaries

| Component | License | Source |
|---|---|---|
| WireGuard for Windows (`wireguard.exe`, invoked via its CLI) | MIT | <https://git.zx2c4.com/wireguard-windows/> |
| Wintun (embedded in `wireguard.exe`, used via its public API) | Wintun prebuilt-binaries license | <https://git.zx2c4.com/wintun/tree/prebuilt-binaries-license.txt> |
| WireGuardNT (kernel driver used by `wireguard.exe`, via public API) | WireGuardNT prebuilt-binaries license | <https://git.zx2c4.com/wireguard-nt/tree/prebuilt-binaries-license.txt> |

> WireGuard components are redistributed **unmodified**, with all original copyright and license notices intact, and are used only through their documented public interfaces.

## 🚀 Network speed test

| Component | License | Source |
|---|---|---|
| **LibreSpeed** (open-source, self-hostable speed test) | LGPL-3.0 | <https://github.com/librespeed/speedtest> |

RIFT measures connection speed using **LibreSpeed**. RIFT does **not** bundle or redistribute any proprietary third-party speed-test client.

## 🛡️ Ad / tracker / malware filter lists — *downloaded on demand*

RIFT’s optional ad/tracker/malware blocking downloads the following public filter lists directly from their maintainers at runtime. They are **not** redistributed inside RIFT. Full credit to their authors:

| List | Author | License |
|---|---|---|
| EasyList, EasyPrivacy, EasyList Italy | The EasyList authors — <https://easylist.to> | GPLv3 / CC BY-SA 3.0 |
| AdGuard DNS filter | AdGuard — <https://github.com/AdguardTeam/AdGuardSDNSFilter> | GPLv3 |
| StevenBlack/hosts | Steven Black — <https://github.com/StevenBlack/hosts> | MIT |
| HaGeZi DNS Blocklists | hagezi — <https://github.com/hagezi/dns-blocklists> | GPLv3 |
| Phishing Army blocklist | Andrea Draghetti — <https://phishing.army> | see upstream |
| urlhaus-based malware-filter | the malware-filter project — <https://gitlab.com/malware-filter> | see upstream |
| Public Suffix List | Mozilla Foundation and contributors — <https://publicsuffix.org> | MPL-2.0 |

## 🧠 On-demand AI models

### 🦙 Built with Llama

RIFT's offline AI ("Mente Locale") is **Built with Llama**. It uses **Meta Llama 3.2 1B Instruct** (text-only), downloaded on demand from Hugging Face and run **locally** on your PC; RIFT does not redistribute the model.

> **Llama 3.2 is licensed under the Llama 3.2 Community License, Copyright © Meta Platforms, Inc. All Rights Reserved.**

| Model | License | Terms |
|---|---|---|
| Meta Llama 3.2 1B Instruct | Llama 3.2 Community License (commercial use permitted) | <https://www.llama.com/llama3_2/license/> · AUP: <https://www.llama.com/llama3_2/use-policy> |

### Offline translation

The **Bergamot / Firefox Translations** NMT models are downloaded on demand from Mozilla and remain under their own licenses.

## 🔤 Fonts

Used in the in-app guide. The main UI uses the Windows system font **Consolas** (referenced by name, not redistributed).

| Font | License | Source |
|---|---|---|
| JetBrains Mono | SIL Open Font License 1.1 | <https://github.com/JetBrains/JetBrainsMono> |
| IBM Plex Sans | SIL Open Font License 1.1 | <https://github.com/IBM/plex> |

---

## ™️ Trademarks

“WireGuard” and the WireGuard logo are registered trademarks of **Jason A. Donenfeld**.
All other product names, logos and brands are the property of their respective owners and are used here **for identification purposes only**.
RIFT Browser is an independent project and is **not** sponsored by, affiliated with, or endorsed by any of them.

---

*Licensing questions or requests:* **CipherVoid** — `ciphervoid@tutamail.com`
