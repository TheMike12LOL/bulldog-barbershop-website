# Bulldog Barbershop — sito vetrina

Sito campagna per Bulldog Barbershop, Viale Francesco Caltagirone 305, 00132 Roma.
Vite + Three.js + GSAP, base `./`, build in `docs/`. Non pubblicato.

## Struttura
- Hero: macchinetta 3D procedurale a destra, BULLDOG verticale, prenotazione e chiamata.
- Capitoli scroll: il prodotto ruota (un giro completo) tra rasatura e taglio/barba,
  con pose in frazioni di viewport per aspect ratio: non copre mai testo o controlli.
- Servizi: sezione a scorrimento laterale (pin + scrub, touch e rotella; swipe nativo
  con `prefers-reduced-motion`). Solo servizi verificati, nessun prezzo.
- Prenotazione: nome/servizio/giorno/ora (giorni di chiusura esclusi, orari passati
  filtrati, fuso Europe/Rome), anteprima messaggio, invio WhatsApp al +39 333 580 5525,
  alternativa telefonica. Badge aperto/chiuso in tempo reale (mar–sab 9:00–19:00).
- Footer: indirizzo, orari, indicazioni stradali, telefono.

## Note
- Font self-hosted: Anton (titoli) + Archivo (testo), in `public/fonts/`.
- Fallback poster SVG senza WebGL; moto ridotto rispettato; rendering in pausa fuori schermo.
- Da confermare con il titolare prima del lancio: WhatsApp sul numero, prezzi,
  P.IVA per il footer, handle Instagram, diritti foto. Vedi `RESEARCH.md`.

## Comandi
`npm run dev` · `npm run build` (output `docs/`)
