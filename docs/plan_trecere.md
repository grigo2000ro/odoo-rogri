# Planul de trecere de la BOCP la Odoo

Scris 18.12.2026. Completează `plan_dezvoltare.md` (ce construim) cu **cum trecem efectiv**, cu două condiții
puse de Grig:
1. **facturarea nu se oprește în timpul zilei** — trecerea se face după program, într-un weekend;
2. **aceeași rutină ca în BOCP** — operatorii găsesc în Odoo aceleași meniuri, cuvinte, etape și butoane, ca
   instruirea să fie scurtă.

## 1. Ideea în trei fraze
- Până la trecere, **BOCP rămâne sistemul real**; Odoo rulează alături, primește aceleași comenzi și îl comparăm zilnic.
- Trecerea se face **vineri seara → luni dimineață, la început de lună**: vineri se facturează normal în BOCP
  până la ora de închidere, peste weekend mutăm datele finale, luni se lucrează în Odoo.
- **BOCP rămâne deschis doar pentru citire** încă 3 luni (istoric, stornări, căutări), ca plasă de siguranță.

Data **stabilită de Grig (18.12.2026): luni, 1 martie 2027** (vineri 26 februarie seara începe mutarea). Început de lună → contabilul
are lunile curate: februarie integral din BOCP, martie integral din Odoo. Data se confirmă doar dacă toate
condițiile de la secțiunea 4 sunt bifate; altfel se mută la 1 aprilie, nu se forțează.

## 2. Aceeași rutină ca în BOCP (ca să nu fie grea instruirea)

### Regula: aceleași cuvinte, aceleași locuri, aceleași clicuri
| În BOCP | În Odoo (cum îl facem) | Stare |
|---|---|---|
| Meniul Comenzi → Ofertare și Comenzi / eCommerce / eMag | Meniul **Comenzi**, aceleași trei intrări | gata (`rogri_comenzi`) |
| Status intern (Nepreluată, În procesare, Pregătită, Predat curierului…) | **Etapă** cu aceleași nume + tablă pe coloane | gata |
| Butoanele **AWB** și **Emite** pe rândul comenzii | aceleași butoane pe rând și pe fișă | Emite gata; AWB după Innoship |
| Vânzări → **Bonuri de vânzare**, filele „De facturat!”, „Ridicare client”, „Avansuri”, „Anulate” | meniul **Vânzări → Bonuri de vânzare** cu aceleași file (în Odoo = comenzile confirmate) | de făcut |
| Bara „Piloți” de jos (comenzi blocate, facturi, livrări) | **bara de alerte** cu aceleași nume și cifre | de făcut |
| Fișa produsului cu „Situație stoc” | butoanele de pe fișa produsului, redenumite ca în BOCP | de făcut |
| Recepții (NIR), Transfer, Inventar, Producție/Conversie (Gestiune) | meniul **Gestiune** cu aceleași intrări | de făcut |
| Rapoarte Gestiune (jurnal mișcări, situația stocurilor…) | meniul **Rapoarte** cu aceleași nume | de făcut |
| Financiare (registru casă/bancă, încasări) — Ana | meniul **Financiare** | de făcut (după ce o vedem pe Ana lucrând) |
| Tipărire factură / aviz / AWB | aceleași documente, aceeași imprimantă, un clic | de făcut |

Ce **nu** copiem: ecranele unu la unu și aspectul. Copiem drumul: *de unde pornește operatorul, ce apasă,
ce cuvânt vede*. Pentru asta, înainte de construcție stăm **30 de minute lângă fiecare rol** și notăm rutina
reală (clic cu clic), apoi o refacem în Odoo.

### Rutinele de reprodus (de completat după observare)
Prima observare (Activity Log, 17.12.2026): `rutine_operatori.md`. Pentru operatori: documentul „Cum lucrăm în
BOCP – înregistrare pași și întrebări” (instrucțiunea „Înregistrare pași” + întrebări pe roluri):
https://claude.ai/artifact/JY5ELikU9TMzvLBK5nQXaw (privat; Grig îl împarte sau îl tipărește). De acolo a ieșit o cerință nouă: Odoo trebuie
să trimită înapoi în magazine **statusul, AWB-ul și factura**, cum face azi BOCP.
- **Call center:** telefon → Ofertare și comenzi → Nou → CUI client (vine din ANAF) → produse → trimite oferta /
  confirmă → etapă.
- **Facturare:** De facturat! → Emite → AWB → tipărește → etapa „Predat curierului”.
- **eCommerce / eMag:** Nepreluate → verifică plata → Pregătită → AWB → factură.
- **Logistică:** recepție (NIR) → transfer între gestiuni → producție cutii → inventar → rapoarte de stoc.
- **Ana (contabilitate):** încasări bancă/casă → facturi neîncasate → export spre WinMentor.

### Instruirea
- **O fișă pe o pagină pentru fiecare rol:** „În BOCP făceai X → în Odoo faci Y”, cu poze din ecran.
- **Exersare pe Odoo de test cu date reale**: fiecare operator face o zi obișnuită (10–15 operații tipice) în
  ultimele 2 săptămâni înainte de trecere; bifăm pe o listă cine le-a făcut pe toate.
- **Câte un „om de sprijin”** pe departament (cel mai rapid), instruit primul, care îi ajută pe ceilalți în
  prima săptămână.
- Două întâlniri scurte de grup (1 oră): una la începutul paralelului, una cu 2–3 zile înainte de trecere.

## 3. Etapele până la trecere

| Etapa | Ce | Când (orientativ) |
|---|---|---|
| A. Construcție | etapele din `plan_dezvoltare.md` (rogri.ro, Innoship, SPV, stocuri, eMag, prețuri) + rutinele de mai sus | până la sfârșitul lui ianuarie 2027 |
| B. Server de producție | serverul B (vezi `analiza-financiara/docs/plan_servere.md`), copii de siguranță, utilizatori | ianuarie 2027 |
| C. Rulare în paralel | Odoo primește toate comenzile (magazine, eMag), comparat zilnic cu BOCP; operatorii exersează | 1–26 februarie 2027 |
| D. Repetiție generală | toată mutarea făcută o dată pe o copie, cu cronometru | sâmbătă 13 februarie 2027 |
| E. Trecerea | vineri 26.02 seara → luni 1.03 | 26 feb – 1 mar 2027 |
| F. Stabilizare | prima săptămână cu sprijin pe loc, verificări zilnice | 1–5 martie 2027 |
| G. Închiderea BOCP | doar citire 3 luni, apoi arhivă (exporturi) și oprirea abonamentului | iunie 2027 |

## 4. Condițiile fără de care NU trecem (bifate în repetiția generală)
- [ ] O factură reală emisă din Odoo **ajunge în SPV** și e **validată de ANAF** (certificatul lui Grig, mediul real,
      pe o factură de probă stornată imediat — de stabilit cu contabilul).
- [ ] **WinMentor** preia facturile Odoo din SPV; contabilul a confirmat cum se face descărcarea de gestiune.
- [ ] **AWB prin Innoship** din Odoo, cu eticheta tipărită.
- [ ] **Magazinele și eMag**: comenzile intră în Odoo, iar **stocul și prețurile pleacă din Odoo spre magazine**
      (după trecere BOCP nu le mai trimite!).
- [ ] **Seria facturilor** Odoo stabilită cu contabilul, diferită de cea din BOCP (fără suprapuneri de numere).
- [ ] Datele curățate: stocurile negative inventariate, CUI-urile dublate, adresele de verificat.
- [ ] Fiecare operator a bifat lista de exerciții; fișele pe rol sunt tipărite.
- [ ] Serverul de producție are copie de siguranță testată (restaurată o dată, cu succes).
- [ ] Repetiția generală a durat **sub 4 ore** și cifrele au ieșit egale cu BOCP.

## 5. Weekendul trecerii, oră cu oră

**Vineri 26 februarie (zi normală de lucru)**
- Toată ziua: **se facturează normal în BOCP.** Nimeni nu lucrează în Odoo de producție.
- 17:00 — ultima verificare: toate facturile BOCP din ziua respectivă sunt **transmise și validate în SPV**.
- 18:00 — închidere: **se opresc Piloții BOCP** (preluarea comenzilor din magazine și eMag, sincronizarea stocului).
  Din acest moment comenzile noi din magazine se adună în magazin; Odoo le citește singur după pornire.
- 18:00–19:00 — **exporturile finale din BOCP** (aceleași scripturi ca în repetiție): stoc pe gestiuni, comenzi
  nefacturate, facturi neîncasate, clienți și prețuri modificate de la ultimul import.

**Vineri seara – sâmbătă (fără clienți afectați)**
- Încărcarea în Odoo de producție: clienți noi, stoc ca inventar de deschidere, comenzi deschise, facturi
  neîncasate (doar pentru urmărirea încasărilor; contabil, ele rămân în WinMentor).
- **Verificări de egalitate** (cifrele trebuie să iasă identic cu BOCP): valoarea stocului pe gestiuni, numărul de
  comenzi deschise, totalul facturilor neîncasate pe client.
- Pornirea legăturilor din Odoo: preluarea comenzilor (magazine, eMag), trimiterea stocului și a prețurilor spre
  magazine, Innoship, SPV.
- Sâmbătă: **o comandă reală cap-coadă** (comandă → factură în SPV → AWB) și comenzile venite peste noapte din
  magazine, lucrate de omul de sprijin.

**Duminică**: rezervă de timp; nimic nou dacă sâmbăta a ieșit bine.

**Luni 1 martie**
- Operatorii pornesc din același meniu ca în BOCP; oamenii de sprijin pe loc.
- Verificări la 10:00 și la 15:00: comenzi intrate, facturi transmise în SPV, AWB-uri, stocul trimis în magazine.

**Ce facem dacă nu merge (întoarcerea)**
- Decizia se ia **luni la 10:00**: dacă nu se poate factura din Odoo, **repornim Piloții în BOCP** și se lucrează
  acolo; comenzile din weekend se introduc în BOCP. Facturile emise deja din Odoo rămân valabile (serie separată).
- Abonamentul BOCP rămâne activ cel puțin o lună după trecere tocmai pentru asta.

## 6. Cazuri speciale după trecere
- **Stornare / retur la o factură emisă în BOCP**: factura de stornare se emite din Odoo, cu trimitere la
  numărul facturii BOCP (de confirmat cu contabilul cum apare în e-Factura).
- **Încasarea unei facturi BOCP**: se înregistrează în Odoo pe factura neîncasată adusă la trecere (și în
  WinMentor, ca acum).
- **Comandă începută în BOCP, nefacturată la închidere**: vine în Odoo ca comandă deschisă și se continuă acolo.
- **AWB-uri generate în BOCP pentru colete încă pe drum**: urmărite în Innoship, nu în Odoo.
- **Clienții portalului B2B BOCP**: anunțați cu o săptămână înainte (adresa nouă, contul nou).

## 7. Ce îmi trebuie de la Grig pentru plan
1. ~~Acordul pe data propusă~~ — **confirmat 18.12.2026: 1 martie 2027.**
2. **Ora de închidere** a facturării vinerea (presupus 18:00).
3. Câte **30 de minute lângă fiecare rol** (call center, facturare, logistică, Ana), ca să notez rutina exactă.
4. Cine sunt **oamenii de sprijin** pe departamente.
5. Întrebările pentru contabil: seria facturilor, stornarea facturilor BOCP, descărcarea de gestiune în WinMentor.
