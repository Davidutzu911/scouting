<p align="center"><img src="logo.png" alt="Caietul scoutului" width="380"></p>

# Caietul scoutului

Aplicație web de scouting fotbalistic, într-un singur fișier (`index.html`). Rulează 100% în browser, fără server, fără API și fără biblioteci externe. Datele rămân pe dispozitivul tău.

## Funcții

- Fișe de jucători: date personale, vârstă calculată automat din data nașterii, poziții, picior, înălțime, valoare de piață, contract, fotografie încărcată de utilizator
- Categorii după vârstă: Adolescent (sub 15), Under (15–21), Matur (22–26), Veteran (27+), Fără dată de naștere
- Note proprii pe atribute (1–10), cu atribute separate pentru portari, și grafic radar
- Status / prioritate (badge-uri colorate), tag-uri libere, potențial, recomandare
- Filtre și sortări în listă, căutare după nume, club, naționalitate și tag-uri
- Jurnal de meciuri vizionate (link video, notă de impact 1–10, etichetă) cu grafic al formei în timp
- Comparare între jucători, cu radar suprapus (head-to-head)
- Rapoarte de scouting în 5 limbi (română, engleză, spaniolă, franceză, germană), export PDF fără biblioteci externe
- Arhivă de rapoarte salvate, copie de siguranță JSON (export/import), rezumat pentru WhatsApp
- Temă luminoasă/întunecată după setarea dispozitivului, design responsive

## Cum o folosești

**Local:** descarcă `index.html` și deschide-l în Chrome sau Edge.

**Online, cu GitHub Pages (recomandat, mai ales pe telefon):**
1. Încarcă fișierele în repository (Add file → Upload files).
2. Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
3. După 1–2 minute aplicația este disponibilă la `https://NUME-UTILIZATOR.github.io/NUME-REPOSITORY/`.

## Datele tale

- Totul se salvează în `localStorage`, în browserul în care lucrezi. Fiecare adresă (alt calculator, alt browser, link GitHub Pages) are propriile date.
- Pentru a muta datele: **Exportă copie de siguranță** în varianta veche, apoi **Importă copie** în cea nouă.
- Dacă ștergi datele site-ului din browser, pierzi datele. Exportă periodic o copie.
- Dacă repository-ul este public, nu încărca în el fișiere de export cu datele tale.

## Limite

- Aplicația nu aduce date din internet. Informațiile (statistici, valori de piață, observații) le introduci tu.
- Textele scrise de tine nu se traduc automat în raport. Se traduc doar etichetele, atributele, pozițiile și celelalte câmpuri fixe.

## Pictogramă pe ecranul principal

Fișierele `icon.png` și `manifest.webmanifest` dau aplicației pictograma ei când o adaugi pe ecranul principal.
- iPhone (Safari): Share → *Add to Home Screen*.
- Android (Chrome): meniul ⋮ → *Add to Home screen* / *Install app*.

Atenție: pe iPhone, aplicația deschisă de pe ecranul principal poate avea propriul spațiu de date, separat de Safari. Mută datele cu *Exportă copie de siguranță* și *Importă copie*.
