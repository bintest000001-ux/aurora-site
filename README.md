# Aurora

Sito statico autosufficiente: **un solo HTML**, un CSS e un JS. Nessuna build, nessuna dipendenza esterna, nessun tracker.

## Cosa contiene

- `index.html` — landing page completa (hero, funzioni, come funziona, prezzi, FAQ).
- `assets/style.css` — tema scuro con sfondo aurora, responsive, `prefers-reduced-motion`.
- `assets/app.js` — menu mobile, reveal allo scroll, anno dinamico.
- `404.html` — pagina di errore coerente.

## Anteprima locale

```bash
cd ~/selfhost/aurora
python3 -m http.server 8082 --bind 127.0.0.1
# http://127.0.0.1:8082
```

Su questo sistema è già attivo come servizio utente `aurora-site.service`.

## Personalizzazione in 3 punti

1. Title e meta description in `<head>` di `index.html`.
2. Testi delle sezioni: cerca `Il tuo posto sul web` e modifica da lì.
3. Colori: in `assets/style.css` cambia `--acc` e `--acc2`.

## Pubblicazione gratuita

### Cloudflare Pages
1. Crea un repo Git con questa cartella e caricalo su GitHub.
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Build command: vuoto. Output directory: `/`.
4. Deploy. Ogni push aggiorna il sito.

### GitHub Pages
1. Push della cartella su un repo pubblico.
2. Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)`.
3. Il sito è su `https://<utente>.github.io/<repo>/`.

### Netlify
1. app.netlify.com → Add new site → Import an existing project.
2. Build command: vuoto. Publish directory: `.`.
3. Deploy.

## Dominio gratuito (DigitalPlat FreeDomain)

1. Registra un nome su <https://dash.domain.digitalplat.org/> (estensioni `.dpdns.org`, `.us.kg`, `.qzz.io`, `.xx.kg`, `.qd.je`).
2. Nel pannello del provider DNS (Cloudflare, Hurricane Electric, ecc.) crea la zona per il dominio.
3. Su DigitalPlat imposta i nameserver indicati dal provider.
4. Nell'host statico aggiungi il dominio personalizzato:
   - Cloudflare Pages: `Custom domains` → aggiungi `tuonome.dpdns.org` (il record CNAME viene creato in automatico se la zona è su Cloudflare).
   - GitHub Pages: aggiungi un file `CNAME` con dentro il dominio e crea un `CNAME` DNS verso `<utente>.github.io`.
5. Attendi la propagazione (da pochi minuti a qualche ora) e verifica:

```bash
dig +short tuonome.dpdns.org
curl -I https://tuonome.dpdns.org
```

## HTTPS

Tutti e tre gli host indicati emettono e rinnovano il certificato in automatico. Non serve configurare nulla.

## Note

- Non ci sono cookie, analytics o font remoti: il sito funziona anche offline.
- La licenza del progetto originale FreeDomain resta quella del repository upstream (AGPL-3.0 per Domain OSS); questa landing è un'opera separata e puoi usarla come preferisci.
