# Visu iekšā

3D pokera spēle pārlūkam latviešu valodā. Texas Hold'em turnīrs pret pieciem datora spēlētājiem: samaksā ieeju, izsit pretiniekus un vinnē balvu vai izlido.

Spēlē nav īstas naudas.

## Kā palaist

Spēlei vajag vietējo serveri, jo tā ielādē 3D modeļus no failiem. Ja ir Python:

```
python -m http.server 8000
```

Pēc tam pārlūkā atver http://localhost:8000

## Kas kur ir

- `index.html` - visa spēle (noteikumi, boti, 3D aina, izvēlnes)
- `lib/three-kit.js` - three.js bibliotēka
- `assets/` - modeļi, animācijas, tekstūras un fonti

## Autori un licences

Modeļu, tekstūru un fontu autori ir failā `LICENCES.txt`.

Spēle taisīta ar Claude (AI) palīdzību.
