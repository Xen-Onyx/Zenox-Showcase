# Zenox

**A fully local, Jarvis-style personal AI assistant for Windows — voice control, desktop automation and a companion phone app. Nothing leaves the PC.**

![Zenox on the desktop and on the phone](images/zenox-3-masaustu-ve-telefon.png)

> This is the public showcase. The source code lives in a private repository.
> [Türkçe açıklama aşağıda ↓](#türkçe)

## Highlights

- **Fully local.** The LLM (Qwen3-4B-Instruct, GGUF via llama.cpp), speech recognition (faster-whisper) and speech synthesis (Supertonic) all run on the PC. No cloud APIs, no API keys.
- **Voice first, in Turkish.** The wake word fires only when Zenox is *addressed* ("Zenox, …"), not when it is *mentioned*. Recognition tolerates mis-hearings and a lisp.
- **Hybrid brain.**
  - A rule-based intent engine handles everyday commands in about 0.1 s without the model: ~85% of a 141-command test set.
  - Everything else goes to the local LLM, which calls tools: 100+ of them for apps, files, media, volume and brightness, Wi-Fi and Bluetooth, windows, screen reading and clicking, reminders and more.
- **Desktop app.**
  - An Electron HUD with a WebGL core and live system telemetry.
  - Chat with visible tool traces, and confirmation cards before risky actions.
  - An animated desktop companion with a mini chat.
- **Phone app** (Android). All traffic goes over Tailscale with per-device keys.
  - Chat and push-to-talk; speech is recognized on the PC.
  - Live screen streaming with touch and trackpad control, plus a keyboard tray.
  - Two-way file transfer.
- **Zenox Deck.** A separate, lightweight app that turns an old Android phone into a Wi-Fi Stream Deck ([details below](#zenox-deck)).
- **Reliability work.**
  - The LLM runs in its own worker process, with GPU offload sized to the free VRAM.
  - A backend watchdog, verified by a 28-scenario simulation.
  - Every flaky Windows API call has a time limit.

## Screenshots

| Desktop: a voice command with tool calls | Phone: live screen with touch control |
|---|---|
| ![Desktop app](images/zenox-1-masaustu.png) | ![Phone app — live screen](images/zenox-2-telefon-canli-ekran.png) |

<sub>Screenshots use the real interfaces with demo data.</sub>

## Zenox Deck

**An old Android phone becomes a Wi-Fi Stream Deck, with frosted-glass pill buttons, real app icons and a big StandBy clock.**

![Zenox Deck on the phone: home page, apps with real icons, StandBy clock and the launch animation](images/deck-1-telefon.png)

- **Separate and lightweight.**
  - The Deck runs its buttons itself, so Zenox's language model, voice and companion never wake up.
  - It works even when Zenox is closed.
  - The PC side uses only the Python standard library.
- **Phone app** (Android, Java + WebView, under 200 KB).
  - A custom launch animation.
  - It finds the PC on the same Wi-Fi by itself; there is no address or QR code to type.
  - New versions arrive over Wi-Fi and install with one tap on the phone.
- **Buttons.**
  - Media, volume, Discord mute and deafen, screenshot, lock, apps and websites.
  - OBS hotkeys on F13–F22. No keyboard has these keys, so they never clash with anything.
  - Before every press, stuck Ctrl/Shift/Alt/Win keys are released, so a button never turns into a shortcut in the app in front.
- **StandBy.** When idle, the phone shows a large clock on black, with the date and its battery level. At night (22:00–07:00) the clock turns red; the screen is never dimmed.
- **Deck Studio on the PC.** Edit with drag and drop, pick icons, record hotkeys, and choose wallpapers and styles. Every change reaches the phone within a second.
- **Secure by default.**
  - The phone pairs once with a 6-digit code; scanning the QR code fills it in.
  - The phone can only press buttons. Changing the layout or running commands works only on the PC.
  - Only local-network and Tailscale addresses are accepted, and wrong codes trigger per-device and global lockouts.
- **Smooth on an old phone.** In the app, live blur is replaced by layered translucency, and the screen is locked to 60 Hz.

![Deck Studio on the PC](images/deck-2-studio.png)

<sub>Real interfaces with demo data (clock, PC load and battery).</sub>

## Architecture

```mermaid
flowchart LR
  subgraph PC["Windows PC · everything runs locally"]
    UI["Electron desktop app<br/>HUD · chat · companion"]
    BE["Python backend<br/>FastAPI + WebSocket"]
    LLM["LLM worker process<br/>Qwen3-4B · llama.cpp"]
    STT["faster-whisper<br/>speech-to-text"]
    TTS["Supertonic<br/>text-to-speech"]
    TOOLS["100+ tools<br/>apps · files · media · system"]
    UI <--> BE
    BE <--> LLM
    BE --- STT
    BE --- TTS
    BE --> TOOLS
  end
  PHONE["Android app<br/>chat · voice · live screen"] <-->|"Tailscale · per-device key"| BE
```

## Tech stack

Python 3.12 · FastAPI · llama-cpp-python (CUDA) · faster-whisper · Silero VAD · Supertonic (ONNX) · Electron · Three.js · Capacitor (Android) · Tailscale

Zenox Deck: Python standard library · vanilla JavaScript · Android WebView (Java)

It runs on a laptop with an RTX 4050 (6 GB VRAM) and 16 GB of RAM.

## Why local?

Voice, screen contents and files never leave the computer, and everything except an explicitly requested web search works offline.

## Development

This is a personal project in active development since September 2026.

---

## Türkçe

**Windows için tamamen bilgisayarda çalışan, Jarvis tarzı kişisel yapay zekâ asistanı: sesle kontrol, bilgisayarı yönetme ve telefon uygulaması. Hiçbir veri bilgisayardan çıkmaz.**

> Bu depo herkese açık vitrindir; kaynak kod gizli bir depoda durur.

- **Tamamen yerel:**
  - Dil modeli (Qwen3-4B-Instruct, llama.cpp), konuşma tanıma (faster-whisper) ve ses sentezi (Supertonic) bilgisayarda çalışır.
  - Bulut servisi ya da API anahtarı yoktur.
- **Önce ses, Türkçe:**
  - "Zenox, …" diye seslenince uyanır; Zenox'tan *bahsedilince* uyanmaz.
  - Yanlış duyulan kelimelere ve pelteklik gibi telaffuz farklarına dayanıklıdır.
- **Karma beyin:**
  - Kural motoru gündelik komutları modele sormadan yaklaşık 0,1 saniyede çözer; 141 komutluk test setinin %85'i bu yoldan gider.
  - Gerisini yerel dil modeli 100'ü aşkın araçla yapar: uygulamalar, dosyalar, medya, ses ve parlaklık, Wi-Fi ve Bluetooth, pencereler, ekranı okuyup tıklama, hatırlatıcılar…
- **Masaüstü uygulaması:**
  - WebGL çekirdekli Electron arayüzü ve canlı sistem göstergeleri.
  - Araç izlerini gösteren sohbet ve riskli işlerden önce onay kartı.
  - Mini sohbetli, hareketli masaüstü arkadaşı.
- **Telefon uygulaması (Android):**
  - Sohbet ve bas-konuş; konuşma tanıma bilgisayarda yapılır.
  - Bilgisayar ekranını canlı izleme; dokunarak, trackpad'le ve klavyeyle kontrol.
  - İki yönlü dosya aktarımı.
  - Bağlantı yalnızca Tailscale üzerinden, cihaz başına anahtarla kurulur.
- **Zenox Deck (eski telefon → Wi-Fi tuş panosu):**
  - Zenox'tan ayrı, hafif bir uygulamadır. Tuşları kendisi çalıştırır; Zenox'un dil modeli, sesi ve masaüstü arkadaşı hiç devreye girmez, Zenox kapalıyken de çalışır.
  - Buzlu cam görünümlü hap tuşlar ve gerçek uygulama simgeleri vardır. Boşta kalınca büyük bir bekleme saati açılır: altında tarih ve telefonun pil yüzdesi yazar, gece kırmızıya döner.
  - Telefon uygulaması (Android) özel bir açılış animasyonuyla açılır. Aynı Wi-Fi'daki bilgisayarı kendisi bulur; yeni sürümünü de Wi-Fi'dan indirir, telefonda tek dokunuşla kurulur.
  - Bilgisayardaki Deck Studio'da sürükle-bırak düzenleme yapılır; her değişiklik telefona 1 saniyede yansır.
  - Telefon yalnızca tuşlara basabilir; düzeni ve ayarları yalnızca bilgisayar değiştirir. Eşleşme bir kerelik 6 haneli kodla yapılır; yalnızca yerel ağdan ve Tailscale'den gelen bağlantı kabul edilir.
- **Sağlamlık:**
  - Dil modeli ayrı bir süreçte çalışır ve boş ekran kartı belleğine göre yüklenir.
  - Backend bekçisi 28 senaryoluk bir benzetimle doğrulanmıştır.
  - Takılabilen Windows çağrılarının her birinin süre sınırı vardır.

Ekran görüntüleri gerçek arayüzlerden, örnek verilerle alınmıştır. Zenox, Eylül 2026'dan beri geliştirilen kişisel bir projedir.
