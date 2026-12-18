# Rutinele operatorilor în BOCP (ce fac efectiv) → ce trebuie să facă Odoo la fel

Sursa: BOCP → Sistem → Activity Log → **Istoric Documente**, citit 18.12.2026 (doar citire). Cele 10.000 de rânduri
afișabile acoperă doar după-amiaza de 17.12.2026 (15:16–21:26), pentru că jurnalul automat („MinutelyCron”, „API”)
scrie ~85% din rânduri. E o zi-eșantion; de completat cu „Înregistrare pași” și întrebările pe rol.

## Cine ce a făcut (17.12.2026, după-amiaza)

| Utilizator | Interval | Ce face, în principal |
|---|---|---|
| **Andreea** | 15:16–16:46 | preia lista de culegere (13×), pune statusul „Ridicare din depozit” / „În procesare”, **creează și finalizează bonuri de vânzare** din comenzi online (7×), **emite factura** din bon (13×) |
| **Mirela** | 15:16–16:40 | preia lista de culegere (13×), **emite factura** (13×), statusuri „Ridicare din depozit”, „Palet”, „Confirmare plată”; de 5 ori eroarea BOCP **„Nu s-a putut determina seria facturii!”** |
| **Georgiana** | 15:33–17:23 | preia lista de culegere (11×), emite factura (11×); **redeschide → modifică → refinalizează** bonuri (12×), ex. șterge linia de transport |
| **Roxana** | 20:17–21:26 (seara) | modifică prețuri și cantități pe bonuri, emite facturi; corectează „RO” la CUI în Agenda contacte |
| **depozit** (cont comun al depozitului) | 16:25–21:02 | **emite AWB-urile prin Innoship** (35×, 1× FanCurier) și pune statusul „Livrată”; de 39× „no eligible couriers for autogen” (AWB-ul automat nu găsește curier → manual) |
| **enia** | 15:26 | finalizează un NIR (recepție) |

## Ce face BOCP singur (automatizările — trebuie refăcute în Odoo)
- **„BOCP AI” la fiecare comandă online:** rezervă produsele din stoc; pentru ce lipsește, generează automat
  necesar/comandă la furnizor; **emite programat bonul de vânzare**.
- **La emiterea facturii:** o finalizează, o **trimite imediat în e-Factura**, o trimite în magazinul online și
  declanșează alertele clientului.
- **Înapoi spre magazin** (WooCommerce / Magento / eMag): statusul intern, AWB-ul și factura se trimit automat
  în comanda din magazin (`on_internal_status_changed`, `on_awb_issued`, `on_fa_issued`).
  → **Cerință nouă pentru Odoo:** la trecere, Odoo trebuie să trimită în magazine statusul, AWB-ul și factura
  (acum `rogri_magazine` doar citește).
- **Urmărirea AWB-urilor** (livrat, refuzat, returnat) din oră în oră.

## Fluxul tipic al unei comenzi online, așa cum îl fac oamenii
1. Comanda intră din magazin → BOCP rezervă stocul și emite singur bonul de vânzare.
2. Operatorul **preia lista de culegere** (Pickerlist → „Preluat”).
3. Pune statusul: În procesare / Ridicare din depozit / Palet / Confirmare plată.
4. **Emite factura** din bon (un clic; BOCP o trimite în e-Factura și în magazin).
5. Depozitul **emite AWB-ul** (Innoship) → statusul devine „Livrată” → magazinul primește AWB-ul.

## Ce îi încurcă (de NU copiat în Odoo)
- **„Nu s-a putut determina seria facturii!”** (Mirela, 5× într-o după-amiază) → în Odoo seria e fixă pe jurnal.
- **Redeschis → modificat → refinalizat** bonuri (Georgiana, 12×) → în Odoo se corectează comanda înainte de
  factură, fără redeschideri; transportul se calculează corect de la început.
- **„Procesare lentă” la factură** (câteva secunde pe factură).
- **AWB automat care nu găsește curier** (39×) → în Odoo, regula de curier după greutate/destinație, clară.
- **Cont comun „depozit”** → în Odoo fiecare om cu contul lui (se vede cine a făcut ce).
- **„RO” corectat de mână la CUI** → în Odoo vine din ANAF (gata, `rogri_anaf`).

## Ce înseamnă pentru „aceeași rutină”
| Pas în BOCP | În Odoo |
|---|---|
| Pickerlist → Preluat | lista de culegere a livrării (picking), buton „Preluat” pe rând |
| Status intern | câmpul Etapă (gata), cu aceleași valori: Ridicare din depozit, Palet, Confirmare plată… |
| Emite factura din bon | butonul **Emite** (gata) + trimitere automată în e-Factura (de făcut, etapa 3) |
| Emis AWB (cont depozit) | butonul **AWB** → Innoship (de făcut, etapa 2) |
| Bon de vânzare creat automat | comanda confirmată automat la preluarea din magazin (la trecere; acum rămâne ofertă) |
| Statusul/AWB-ul/factura ajung în magazin | trimitere înapoi în WooCommerce/Magento/eMag (**de adăugat în plan**) |
