# Documentație

## Cerințe funcționale
- Login cu validare: câmpuri obligatorii, parolă de minimum 6 caractere, mesaj la date greșite.
- Dashboard: listă, căutare după denumire, filtre după marcă și categorie, adăugare, modificare, ștergere.
- Formular: denumire, marcă, categorie, preț (număr mai mare ca 0), statut Disponibil/Indisponibil; toate obligatorii.
- Statistici: total produse, distribuție pe categorii, număr de produse disponibile.

## Cerințe nonfuncționale
- Stil unic: albastru închis #182238, albastru #3143A8, galben #F2B632, roșu #B42335; font Inter.
- Meniu lateral fix pe toate ecranele.
- Utilizatorul nu vede butoanele Adaugă, Modifică, Șterge.

## Navigare în prototip
| De la | Element | Către |
|---|---|---|
| Login | Demo admin | 02 Dashboard administrator |
| Login | Demo user | 03 Dashboard utilizator |
| 02 | Adaugă produs / Modifică | 04 Formular |
| 04 | Salvează / Anulează | 02 |
| 02 | Șterge | 05 Confirmare |
| 05 | Șterge produsul / Anulează | 02 |
| 02 | Statistici | 06 Statistici |
| 03 | Statistici | 07 Statistici utilizator |
| 06 / 07 | Produse | 02 / 03 |
| Orice ecran | Deconectare | 01 Login |

