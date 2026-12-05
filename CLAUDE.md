# CLAUDE.md — petecurate.ro

Site de o pagină pentru PeteCurate: curățare canapele, saltele și tapițerii la domiciliu
în Cluj-Napoca și Florești. **Lucrare mică, făcută pentru Vlad**, proprietarul
serviciului — nu e un produs propriu. E în producție și nu se dezvoltă; se schimbă
doar la cererea lui.

- Tot site-ul e în `index.html` (HTML + CSS + JS inline), plus logo, 17 poze de
  portofoliu, `robots.txt` și `sitemap.xml`. Fără server, fără bază de date, fără login.
- **Push pe `main` = publicare automată** prin FTP la gazda domeniului
  (`.github/workflows`). Verifică pagina local înainte de push; nu există mediu de test.
- Pagina conține afirmații comerciale (garanție 100%, peste 500 de recenzii, deplasare
  gratuită) și datele de contact ale serviciului. **Nu le modifica și nu adăuga
  afirmații noi fără confirmarea lui Dragos** — e un serviciu real, nu o demonstrație.
- Datele structurate și `sitemap.xml` țin de căutarea locală: dacă schimbi servicii,
  orașe sau prețuri în pagină, actualizează-le în același commit.

## Incubator de idei

La finalul unei sesiuni cu schimbări importante, actualizează fișa acestui proiect din
incubator și rândul lui din Sheet-ul „Incubator de idei” (Google Drive, folderul
**Dragos + Agnes / Incubator de idei**).

- Fișa proiectului: **„Fișă - PeteCurate”**.
- Citește mai întâi **„00 CITEȘTE - reguli incubator”** și respectă-l întocmai:
  secțiunile sunt fixe, cele de stare se rescriu (nu se adaugă la ele), jurnalul primește
  un singur rând pe sesiune, fără cod, comenzi, căi de fișiere sau secrete.
- În Sheet se schimbă doar **Stare**, **Următorul pas** și, dacă s-a schimbat,
  **Problema rezolvată**. Notele 1-5 și rândurile altor proiecte nu se ating.
