# Tabla de meditații

O tablă albă online pentru meditații la distanță: profesorul scrie cu tableta grafică (de exemplu Wacom), iar elevul vede totul în timp real și vorbesc prin voce direct în pagină.

## Funcții

- Scris în timp real, cu sensibilitate la apăsare (pix, marker, radieră, 5 culori, 3 grosimi)
- Voce între profesor și elev (WebRTC, direct între calculatoare)
- Încărcare PDF sau poze ca pagini pe care se poate scrie
- Pagini cu pătrățele, cu linii sau albe; elevul urmărește pagina și zona profesorului
- Lecțiile se salvează automat în browser și se pot descărca ca PDF sau ca fișier de rezervă
- Link fix pentru elev, același la fiecare lecție

## Cum funcționează

Totul e într-un singur fișier, `index.html`, fără server propriu. Conectarea folosește [PeerJS](https://peerjs.com/) (serviciul lor gratuit de semnalizare), PDF-urile sunt citite cu [pdf.js](https://mozilla.github.io/pdf.js/), iar exportul PDF folosește [jsPDF](https://github.com/parallax/jsPDF).

Pentru ca microfonul să funcționeze, pagina trebuie servită prin https (de exemplu pe Netlify sau GitHub Pages).

Instrucțiunile de folosire sunt în [GHID.md](GHID.md).
