# Workout Tracker — Istruzioni installazione

## Come installare sul telefono in 5 minuti

### 1. Crea un account GitHub (gratis)
Vai su https://github.com e registrati.

### 2. Crea un nuovo repository
- Clicca su "New repository"
- Nome: `workout-tracker`
- Seleziona **Public**
- Clicca "Create repository"

### 3. Carica i file
Clicca su "uploading an existing file" e trascina tutti e 4 i file:
- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

Poi clicca "Commit changes".

### 4. Attiva GitHub Pages
- Vai in **Settings** → **Pages**
- Source: seleziona `main` branch
- Clicca **Save**
- Dopo 1-2 minuti il sito è live su:
  `https://TUO_USERNAME.github.io/workout-tracker/`

---

## Installa sul telefono

### Android (Chrome) ✅ Metodo migliore
1. Apri il link in Chrome
2. Apparirà automaticamente il banner "Aggiungi alla schermata Home"
3. Oppure: menu (⋮) → "Aggiungi a schermata Home"
4. L'app si installa come app nativa, con icona e schermata di avvio

### iPhone (Safari) ✅
1. Apri il link in **Safari** (non Chrome)
2. Tocca il tasto **Condividi** (il quadrato con la freccia su)
3. Scorri e tocca **"Aggiungi a schermata Home"**
4. Dai un nome e tocca **Aggiungi**

---

## Note importanti
- **I dati sono salvati localmente** sul telefono — non vanno mai online
- **Funziona offline** dopo la prima apertura (il service worker mette tutto in cache)
- Se disinstalli e reinstalli l'app, i dati vengono persi — fai un backup copiando il JSON dal localStorage se necessario

---

## Aggiornare l'app
Per aggiornare in futuro: modifica i file su GitHub, il service worker aggiornerà automaticamente l'app entro 24h (o riaprendola manualmente).
