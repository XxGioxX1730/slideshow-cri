# Slideshow Foto — Web PWA per CRI Correggio

Versione web (PWA) deployabile su **Render** (gratis), **Vercel**, **Netlify** o qualsiasi hosting statico. Funziona su iPad, iPhone, Android, PC via browser.

## 🚀 Deploy su Render (gratis, 1 click)

1. **Fork/Clona questo repo** su GitHub/GitLab
2. Vai su [render.com](https://render.com) → **New +** → **Blueprint** → Connetti il repo
3. Render rileva `render.yaml` e crea il servizio automaticamente
4. Attendi il build (2-3 min) → **Live!** URL tipo `https://slideshow-foto.onrender.com`

### Alternativa: Static Site su Render
Se preferisci solo file statici (senza Node):
1. **New +** → **Static Site**
2. Build Command: `echo "static"` (o lascia vuoto)
3. Publish Directory: `public`
4. Done!

## 🏃‍♂️ Test in locale

```bash
cd slideshow-web
npm install
npm start
# Apri http://localhost:3000
```

## 📱 Installazione su iPad (PWA)

1. Apri l'URL in **Safari** su iPad
2. Tocca **Condividi** (□↑) → **Aggiungi a Home**
3. L'app appare come icona nativa, apre a schermo intero senza barra Safari

## ✨ Funzionalità complete

| Feature | Implementazione |
|---------|----------------|
| **Fullscreen reale** | Canvas a tutto schermo, zero UI durante riproduzione |
| **Foto normali + speciali** | Due liste drag&drop, add/remove/riordina |
| **Sequenza CRI-STMAS** | Rossa(10s) → 5N(5s) → Verde(10s) → 5N → Rossa... |
| **Durata separate** | Stepper: normali 5s / speciali 10s / intervallo 5 |
| **Sfondo sfocato** | Downscale→blur→upscale (canvas, come Python) |
| **Import iPad nativo** | Libreria Foto, Files, Cartelle, Fotocamera |
| **Export video** | WebM VP9 1080p/4K via MediaRecorder + canvas.captureStream |
| **Persistenza** | localStorage (sopravvive a riavvii/chiusure) |
| **Grafiche incluse** | `grafica_rossa.png` / `grafica_verde.png` in `public/` |
| **Offline** | Service Worker cache tutto al primo caricamento |
| **Landscape only** | Hint rotazione su mobile portrait |

## 🎮 Controlli Player

| Azione | Gesture |
|--------|---------|
| Play/Pausa | Tap centro controlli |
| Precedente | Tap sinistra |
| Successiva | Tap destra |
| Mostra/nascondi controlli | Tap singolo ovunque |
| **Esci** | **Tap lungo (0.5s)** ovunque |
| Tastiera (PC) | Spazio=play/pausa, ←/→=nav, Esc=esci |

## ⚙️ Configurazione salvata

Tutto in `localStorage` (chiave: `slideshow_foto_config_v2`):
- Liste foto (con blob per file locali)
- Durate, intervallo, modalità ordine/speciali
- Risoluzione export
- Upscale on/off

## 📦 Struttura progetto

```
slideshow-web/
├── public/
│   ├── index.html      # App completa (HTML+CSS+JS)
│   ├── sw.js           # Service Worker
│   ├── manifest.json   # PWA manifest
│   ├── grafica_rossa.png
│   └── grafica_verde.png
├── server.js           # Express server per Render
├── package.json
├── render.yaml         # Blueprint Render
└── README.md
```

## 🔧 Personalizzazione

### Cambiare grafiche CRI-STMAS
Sostituisci `public/grafica_rossa.png` e `public/grafica_verde.png` (max 1920px lato lungo consigliato).

### Modificare default
In `index.html` → variabile `state` (riga ~360):
```js
let state = {
  normalDuration: 5,
  specialDuration: 10,
  specialInterval: 5,
  orderMode: 'random',
  specialMode: 'rotation',
  upscale: true,
  exportResolution: '1080p'
};
```

### Aggiungere lingue
Aggiungi traduzioni nell'oggetto `state` e aggiorna i testi nell'HTML.

## 🐛 Limiti noti

| Limite | Workaround |
|--------|------------|
| **Export = WebM VP9** (non MP4) | Browser non supportano MP4 encoding nativo. Usa ffmpeg online o VLC per convertire. |
| **File locali = blob URL** | Persistono in localStorage ma se cancelli dati browser perdi i file. Usa "Libreria Foto" per persistenza reale. |
| **4K export** | Pesante su mobile. Funziona su iPad Pro/desktop. Su device vecchi usa 1080p. |
| **Safari iOS < 16** | `captureStream`/`MediaRecorder` supporto limitato. iOS 16+ consigliato. |

## 📄 Licenza

Proprietario — Sviluppato per **Croce Rossa Italiana — Comitato di Correggio**.

## 🆘 Supporto

- **Deploy fallito**: Controlla log Render → "Build successful" + "Server listening on port"
- **Foto non caricano**: Verifica permessi Safari → Impostazioni → Safari → Foto → "Tutte le foto"
- **Export non parte**: Serve HTTPS (Render lo dà gratis) + iOS 16+ / Chrome 90+ / Firefox 88+
- **Schermo si spegne**: L'app disabilita idle timer ma iOS può ignorarlo. Tocca ogni tanto.

---

**Versione**: 1.0 Web PWA  
**Target**: iPadOS 16+ / iOS 16+ / Android 10+ / Desktop moderno  
**Deploy**: Render Free Tier (750h/mese gratis)  
**Costo**: **0 €**