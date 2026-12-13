<div align="center">

<img src="docs/assets/logo.svg" width="120" height="120" alt="CutNet logo">

# CutNet

### Cut any Android app off the internet. One tap. No root.

CutNet blocks Wi-Fi and mobile data for the apps you pick, while the rest of your phone stays online.
It works with a local, on-device filter: no servers, no account, nothing leaves your phone.

<a href="https://play.google.com/store/apps/details?id=com.cutnet.openapps&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme"><img src="https://img.shields.io/badge/Google_Play-Get_it_free-000000?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get CutNet on Google Play" height="40"></a>
<a href="https://nourddinak.github.io/CutNet/"><img src="https://img.shields.io/badge/Website-CutNet-E9B949?style=for-the-badge&logo=googlechrome&logoColor=black" alt="CutNet website" height="40"></a>
<a href="https://github.com/nourddinak/CutNet/stargazers"><img src="https://img.shields.io/github/stars/nourddinak/CutNet?style=for-the-badge&logo=github&color=141518" alt="GitHub stars" height="40"></a>

![Android](https://img.shields.io/badge/Android-app-3DDC84?logo=android&logoColor=white)
![No root](https://img.shields.io/badge/root-not%20needed-141518)
![No account](https://img.shields.io/badge/account-none-141518)
![On-device](https://img.shields.io/badge/traffic-100%25%20on--device-E9B949)
![No ads](https://img.shields.io/badge/ads-none-141518)
![Price](https://img.shields.io/badge/price-free-2FA36B)

<img src="docs/assets/screens/start.webp" width="150" alt="CutNet start screen"> <img src="docs/assets/screens/home.webp" width="150" alt="CutNet home screen with Social and Gaming profiles"> <img src="docs/assets/screens/online.webp" width="150" alt="Gaming profile on: 7 apps cut off, the rest stays online"> <img src="docs/assets/screens/private.webp" width="150" alt="Allow the local VPN: nothing is sent anywhere">

⭐ **If CutNet helps you, please star this repo. It helps other people find it.**

[**📲 Get it on Google Play**](https://play.google.com/store/apps/details?id=com.cutnet.openapps&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme) &nbsp;·&nbsp;
[Website](https://nourddinak.github.io/CutNet/) &nbsp;·&nbsp;
[Features](#-features) &nbsp;·&nbsp;
[How it works](#%EF%B8%8F-how-it-works) &nbsp;·&nbsp;
[Privacy](#-privacy) &nbsp;·&nbsp;
[FAQ](#-faq)

🌍 **English** · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Italiano](docs/i18n/README.it.md) · [Nederlands](docs/i18n/README.nl.md) · [Polski](docs/i18n/README.pl.md) · [Русский](docs/i18n/README.ru.md) · [Українська](docs/i18n/README.uk.md) · [Türkçe](docs/i18n/README.tr.md) · [العربية](docs/i18n/README.ar.md) · [فارسی](docs/i18n/README.fa.md) · [اردو](docs/i18n/README.ur.md) · [हिन्दी](docs/i18n/README.hi.md) · [বাংলা](docs/i18n/README.bn.md) · [Bahasa Indonesia](docs/i18n/README.id.md) · [Tiếng Việt](docs/i18n/README.vi.md) · [ไทย](docs/i18n/README.th.md) · [中文](docs/i18n/README.zh-CN.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md)

</div>

---

## 🤔 Why CutNet

Some apps don't need the internet to do their job, and some you'd simply like to keep quiet for a while: social apps during work, games during exams, a video app at night, an app that eats your mobile data in the background.

Android has no simple switch to take **one app** offline while everything else keeps working. Turning off Wi-Fi and mobile data cuts your whole phone off. Most firewalls need root.

**CutNet adds that switch, per app, in one tap, without root.**

## ✨ Features

| | |
|---|---|
| ✂️ **Cut internet per app** | Pick the apps that lose internet. Every other app keeps its normal connection. |
| 📶 **Wi-Fi and mobile data** | A blocked app loses both, until you turn the profile off. |
| 🗂️ **Profiles** | Group apps into profiles like **Social**, **Gaming**, **Focus** or **Night**, and switch them in one tap. |
| 🔔 **Quick Settings tile** | Pick a profile right from the notification shade. |
| 🧩 **Home screen widget** | Your profiles on the home screen, one tap each. |
| 🔁 **Back after a restart** | CutNet turns your firewall back on when the phone restarts. |
| 🔓 **No root** | Works on any phone through Android's own VPN service. |
| 🙅 **No account** | Nothing to sign up for. Open the app and go. |
| 🔐 **100% on-device** | Blocked traffic is dropped on your phone. No servers, no proxies. |
| 🎨 **Clean, simple design** | Three steps to set up. Big buttons, little text. |

## 📲 Get CutNet

<a href="https://play.google.com/store/apps/details?id=com.cutnet.openapps&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme"><img src="https://img.shields.io/badge/Google_Play-Get_it_free-000000?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get CutNet on Google Play" height="44"></a>

CutNet is **free on [Google Play](https://play.google.com/store/apps/details?id=com.cutnet.openapps&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme)**. Search for **CutNet - App Internet Blocker** or open the link above on your Android phone.

## 🚀 How to use it

Three steps, that's it.

1. **Create a profile.** Name it after a moment: *Focus*, *Gaming*, *Night*.
2. **Pick the apps.** Only those apps lose internet. Everything else is untouched.
3. **Tap Activate.** From the app, the Quick Settings tile or the home screen widget. Tap **Turn off** to give the apps their internet back.

The first time, Android asks you to allow CutNet's **local VPN**. That's how Android lets an app block other apps without root (see below).

## ⚙️ How it works

CutNet uses Android's official **VpnService** to create a small filter that runs entirely on your phone.

```
   Apps in the active profile              Every other app
   (Social, Games, Videos…)                (Maps, Mail, Bank…)
            │                                       │
            ▼                                       ▼
   ┌──────────────────────┐              normal Wi-Fi / mobile data
   │  CutNet local filter │                         │
   │  (on your phone)     │                         ▼
   └──────────┬───────────┘                    the internet
              │
              ▼
        packets dropped
     never sent anywhere
```

- Only the apps you add to the active profile are sent into the local filter. Their traffic is **dropped on the device**.
- Apps you don't block are not routed through CutNet at all. CutNet doesn't see their traffic.
- Nothing is forwarded, proxied, decrypted or logged, and CutNet never installs certificates.

## 🔐 Privacy

> [!IMPORTANT]
> **Android calls it a VPN, but nothing leaves your phone.** CutNet doesn't even ask for internet access for itself.

- **No servers.** Your traffic is never routed or sent anywhere, including to us.
- **No account, no sign-up.**
- **No ads, no analytics, no crash reporting, no tracking SDKs.** No data collected or shared.
- Your profiles (names and the apps in them) stay in the app's local storage, are excluded from cloud backups and are erased when you uninstall CutNet.

Full policy: **[CutNet privacy policy](https://nourddinak.github.io/apps-privacy/cutnet.html)**.

<details>
<summary><b>Permissions and why they're needed</b></summary>

| Permission | Why |
|---|---|
| VPN connection | Creates the local blocking filter on your phone |
| Installed apps list | Shows you which apps you can block. The list stays on your phone |
| Notifications | Shows the firewall status and a **Turn off** button while a profile is on |
| Run at startup | Turns your firewall back on after the phone restarts |
| No battery limit (optional) | Only if you allow it, so Android doesn't stop the firewall to save power |
| ~~Internet~~ | **Not requested.** CutNet never connects to the internet itself |

</details>

## 💡 Good for

- 📵 Silencing distracting apps while you work or study
- 📉 Saving mobile data
- 🎮 Keeping games and offline apps offline
- 🕵️ Stopping apps from sending data in the background
- 🌙 A calmer phone at night, without turning everything off

## ⚠️ Good to know

- **One VPN at a time.** Android runs one VPN at a time, so CutNet can't run alongside another VPN app.
- **Battery savers.** Some phones close background apps to save battery. If CutNet turns off by itself, allow it to run in the background (CutNet offers this as an optional step).

## ❓ FAQ

<details>
<summary><b>How do I block internet for one app on Android?</b></summary>

Install CutNet, create a profile, add the app and tap **Activate**. That app loses Wi-Fi and mobile data; the rest of your phone stays online.
</details>

<details>
<summary><b>Do I need root?</b></summary>

No. CutNet uses Android's own VPN service, so it works without root.
</details>

<details>
<summary><b>Does my traffic go through a VPN server?</b></summary>

No. The VPN is local. Traffic from blocked apps is dropped on your phone, and apps you don't block keep their normal connection.
</details>

<details>
<summary><b>Does it block both Wi-Fi and mobile data?</b></summary>

Yes. A blocked app loses both until you turn the profile off.
</details>

<details>
<summary><b>Will my other apps still work?</b></summary>

Yes. Only the apps in the active profile go offline. Calls, texts and every other app keep working.
</details>

<details>
<summary><b>Can I use CutNet with another VPN?</b></summary>

Not at the same time. Android allows one VPN at a time, so turning one on turns the other off.
</details>

<details>
<summary><b>Is CutNet free?</b></summary>

Yes. CutNet is free on Google Play, with no account and no sign-up.
</details>

<details>
<summary><b>What's in this repository?</b></summary>

CutNet's website, documentation and translations. The app itself is published on [Google Play](https://play.google.com/store/apps/details?id=com.cutnet.openapps&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme).
</details>

## 🌐 Website and llms.txt

- Website: **[nourddinak.github.io/CutNet](https://nourddinak.github.io/CutNet/)**, built from [`docs/`](docs) and deployed to GitHub Pages by [GitHub Actions](.github/workflows/pages.yml) on every push to `main`.
- [`llms.txt`](llms.txt): a short, plain-text summary of CutNet for AI assistants and search tools.

## ⭐ Star history

<a href="https://star-history.com/#nourddinak/CutNet&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=nourddinak/CutNet&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=nourddinak/CutNet&type=Date">
    <img alt="Star history chart" src="https://api.star-history.com/svg?repos=nourddinak/CutNet&type=Date" width="600">
  </picture>
</a>

If CutNet gave you a calmer phone or saved your data, a ⭐ helps others find it.

## 🤝 Feedback and translations

Found a bug, or have an idea? [Open an issue](https://github.com/nourddinak/CutNet/issues). Tell us your phone model and Android version.
Spotted a mistake in a translation? Edit the file in [`docs/i18n/`](docs/i18n) and open a pull request.

---

<sub>Keywords: block internet for app Android · app internet blocker · no root firewall · per-app firewall · block Wi-Fi and mobile data per app · disable internet for specific apps · data saver · focus · digital wellbeing · NetGuard alternative · VpnService firewall</sub>
