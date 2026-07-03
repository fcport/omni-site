# omni-site

Sito pubblico di **Omni** — al momento serve solo l'**informativa sulla privacy**,
richiesta come URL pubblico dagli store (Apple App Store e Google Play).

> ⚠️ Repo **pubblico** e separato di proposito: il codice dell'app vive nel repo
> privato `tuttosm` e **non** deve diventare pubblico. Qui ci sta solo materiale
> destinato a essere pubblicato (pagine legali, eventuale landing).

## Contenuto
- `index.html` — mini landing.
- `privacy/index.html` — informativa sulla privacy (URL stabile: `…/privacy/`).

La privacy è la versione web del testo canonico mostrato in-app
(`lib/features/privacy/privacy_policy_screen.dart` nel repo dell'app). Quando
cambia in modo sostanziale, aggiorna **entrambi** e incrementa
`versionePolicyCorrente` nell'app.

## Come pubblicarlo (una volta sola)

```bash
cd E:/GIT/omni-site
git init -b main
git add .
git commit -m "Sito pubblico Omni: informativa privacy"

# Crea il repo PUBBLICO e fai push (serve gh autenticato):
gh repo create omni-site --public --source=. --remote=origin --push
```

Poi abilita GitHub Pages:
1. Repo su GitHub → **Settings › Pages**
2. **Source: Deploy from a branch** → Branch **main** / cartella **/(root)** → Save
3. Dopo ~1 minuto il sito è online.

### URL risultanti
- Home: `https://<tuo-utente>.github.io/omni-site/`
- **Privacy (da incollare negli store):** `https://<tuo-utente>.github.io/omni-site/privacy/`

> Con l'utente attuale: `https://fcport.github.io/omni-site/privacy/`

## Prima del lancio
- [ ] Sostituire `PLACEHOLDER@omni.sm` in `privacy/index.html` col recapito reale.
- [ ] Far validare il testo legalmente (titolare del trattamento, dati societari SM).
- [ ] (Opzionale) dominio custom `omni.sm`: aggiungere un file `CNAME` e puntare il DNS.
