# Activitat 8 — Centralitat: mitjana, mediana i moda

*Laboratori · Google Sheets · Relacionat amb [Bloc 3 — Mesures de centralitat](../../teoria/03_mesures_centralitat.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat8_Centralitat_Mitjana_Mediana_Moda_Sheets.pdf){ .md-button }

## Context

Fins ara hem descrit les dades amb taules i gràfics. Però sovint necessitem **un sol número** que representi tot un conjunt de dades: "un estiu típic a Nulles té ___ nits tropicals". Aquest número és una **mesura de centralitat**, i n'hi ha tres de molt conegudes: la **mitjana**, la **mediana** i la **moda**. Cadascuna respon a una idea diferent de "típic":

- **Mitjana**: el punt d'equilibri de les dades (suma de tots els valors dividida pel nombre de valors).
- **Mediana**: el valor que deixa el 50% de les dades per sota i el 50% per sobre.
- **Moda**: el valor més freqüent.

La variable que estudiem és el **nombre de nits tropicals en un estiu** (juny–setembre), una per any: tenim **76 valors** (1950–2025). Per què interessa? Perquè la pregunta natural és *"quantes nits tropicals té un estiu normal a Nulles?"*, i la resposta depèn de quina mesura triem. Veurem que mitjana i mediana **no coincideixen** i entendrem per què, i comprovarem com **resisteix** cada una a un valor extrem.

## Objectius

- Calcular la mitjana, la mediana i la moda **a partir de la taula de freqüències** i amb les funcions `MITJANA`, `MEDIANA` i `MODA`.
- Interpretar la diferència entre mitjana i mediana com a senyal d'**asimetria**.
- Comprovar que la mitjana és **sensible als valors extrems** i la mediana no.
- Calcular la mitjana de **dades agrupades** (amb marques de classe) i comparar-la amb la real.
- Comparar la centralitat entre **dècades**.

## Treballem amb Google Sheets

Partim de les dades de l'Activitat 0 (pestanya `Dades`, amb les columnes ANY, MES, DIA, PPT, TX i TN).

### Pas 0 — Les nits tropicals de cada estiu

En una pestanya nova, escriu els anys 1950–2025 a la columna A (de la fila 2 a la 77). A la B:

```
=COMPTA.SI.CONJ(Dades!A:A; A2; Dades!B:B; ">=6"; Dades!B:B; "<=9"; Dades!F:F; ">=20")
```

**Explicació:** compta les files on l'any és A2, el mes és entre 6 i 9 (dos criteris sobre la mateixa columna) i `TN ≥ 20`. Obtindràs els 76 valors, un per estiu. A partir d'ara treballem amb el rang `B2:B77`. Si el teu Sheets està en anglès, la funció és `COUNTIFS`.

### Pas 1 — La mitjana, des de la taula de freqüències

Al Bloc 3, la mitjana es calcula amb la fórmula

$$\bar{x} = \sum x_i \cdot f_i = \frac{\sum x_i \cdot n_i}{N}$$

on $x_i$ són els valors diferents, $n_i$ quantes vegades apareix cada un i $N$ el total. Fem-ho **tal com diu la fórmula**. Primer construïm la taula de freqüències: a la columna D escriu 0, 1, 2, ..., 47 (els valors possibles de nits tropicals, de la fila 2 a la 49) i a la E:

```
=COMPTA.SI($B$2:$B$77; D2)
```

arrossegada cap avall fins a la fila 49. La columna E diu quantes vegades apareix cada nombre de nits tropicals (per exemple, "9 nits tropicals" en 7 estius). Ara apliquem la fórmula:

```
=SUMAPRODUCTE(D2:D49; E2:E49) / SUMA(E2:E49)
```

**Explicació:**

- `SUMAPRODUCTE(a; b)` multiplica **element a element** (el primer pel primer, etc.) i suma: és exactament $\sum x_i \cdot n_i$.
- `SUMA(E2:E49)` és el total $N$ (76 estius).
- Resultat: **13,51** nits tropicals per estiu.

Sheets té la funció `MITJANA`, que calcula la mitjana directament a partir de les dades:

```
=MITJANA(B2:B77)
=SUMA(B2:B77) / COMPTA(B2:B77)
```

Les dues donen 13,51: `MITJANA` és exactament la suma dividida pel nombre de valors. Comprova que els tres càlculs coincideixen: és la millor manera de verificar que has entès la fórmula.

### Pas 2 — La mediana

Per trobar la mediana, ordenem els 76 valors i busquem el del mig. Com que 76 és **parell**, no hi ha un únic valor central: n'hi ha dos (el 38è i el 39è) i prenem la **mitjana dels dos** (Bloc 3).

Per veure-ho, copia els valors de la columna B a una columna lliure i ordena'ls de menor a major (amb les opcions d'ordenació del menú **Dades**). Els valors de la 38a i la 39a posició són 10 i 10. La funció `MEDIANA` ho fa tot d'una vegada:

```
=MEDIANA(B2:B77)
```

**Explicació:** `MEDIANA` ordena internament els valors i retorna el central (o la mitjana dels dos centrals si el nombre de valors és parell). Resultat: **10** nits.

**Primera conclusió:** mitjana = 13,5 > mediana = 10. *La meitat dels estius tenen 10 nits tropicals o menys*, però alguns estius molt calorosos fan pujar la mitjana.

### Pas 3 — La moda

La moda és el valor amb més repeticions. Sheets té la funció:

```
=MODA(B2:B77)
```

que dona 0. Atenció: **`MODA` retorna només un valor** (el primer en cas d'empat), de manera que **no et dirà que la distribució és bimodal**. Per veure-ho tot, mira la taula de freqüències del Pas 1 (columnes D i E) i busca els valors amb la freqüència més alta (la més gran de la columna E, que és 7).

**Explicació:** els valors **0 i 9** nits tropicals tenen la freqüència màxima (7 estius cadascun). És una distribució **bimodal** (Bloc 3), tot i que `MODA` només n'indica un.

### Pas 4 — Mitjana contra mediana: l'asimetria

Fem l'histograma de les nits tropicals per any: selecciona `B2:B77` → **Inserir → Gràfic → Histograma**, i a **Personalitza → Histograma** posa **Mida del segment = 5**, **Valor mínim = 0** i **Valor màxim = 50**. Afegeix títol i noms d'eixos ("Nits tropicals en un estiu" i "Nombre d'anys").

El gràfic mostra moltes barres a l'esquerra (estius amb poques nits tropicals) i una cua que s'allarga cap a la dreta amb pocs estius amb moltes nits (42, 45, 47...).

**Interpretació:** la distribució té una **cua llarga cap a la dreta** (pocs estius amb moltes nits: 42, 45, 47...). Això estira la mitjana cap a la dreta, mentre que la mediana (que només depèn de la posició) es queda més a prop de la majoria. **Regla pràctica:** si mitjana > mediana, la distribució és **asimètrica per la dreta**; si mitjana < mediana, per l'esquerra.

Comprova-ho amb la temperatura mínima de **totes les nits d'estiu**. Necessites la pestanya `estiu` (la de l'Activitat 6 i 7); si no la tens, crea-la amb:

```
=FILTRA(Dades!A2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9))
```

i calcula, sobre la columna de `TN` (la F d'aquesta pestanya):

```
=MITJANA(estiu!F:F)
=MEDIANA(estiu!F:F)
```

Obtindràs 16,54 i 16,8. Aquí passa el contrari: mitjana (16,54) < mediana (16,8), una cua cap a l'esquerra (algunes nits d'estiu fresques fan baixar la mitjana).

### Pas 5 — Sensibilitat als valors extrems

Agafem la dècada de 2000, amb els valors de nits tropicals dels seus 10 estius (anys 2000–2009, files 52 a 61 de la columna B): 13, 17, 5, 42, 32, 27, 9, 11, 10, 18.

Copia aquests 10 valors a una columna lliure i enganxa'ls com a valors (no com a fórmula), perquè en puguis canviar un. Calcula `MITJANA` i `MEDIANA`:

| | Mitjana | Mediana |
|---|---|---|
| Valors originals | 18,4 | 15 |

Ara imaginem un **error de teclat**: canvia el quart valor (42) per 420 per equivocació i observa els resultats:

| | Mitjana | Mediana |
|---|---|---|
| Amb 420 en lloc de 42 | 56,2 | 15 |

**Explicació:** només hem canviat un valor. La mitjana s'ha triplicat (de 18,4 a 56,2); la mediana **no s'ha mogut**. Diem que la mediana és **robusta** davant dels valors extrems, mentre que la mitjana és **sensible**.

### Pas 6 — Per dècades

A la columna C de la pestanya del Pas 0, escriu la dècada de cada any: `=ENT(A2/10)*10` (de la fila 2 a la 77). Per calcular la mitjana d'una dècada:

```
=MITJANA.SI(C2:C77; 1950; B2:B77)
```

Sheets no té una funció `MEDIANA.SI`, però es pot fer amb:

```
=MEDIANA(FILTRA(B2:B77; C2:C77=1950))
```

Construeix la taula de les 8 dècades (1950, 1960, ..., 2020) i fes-ne un gràfic de columnes (**Inserir → Gràfic → Gràfic de columnes**) amb la mitjana de cada dècada.

Has d'obtenir:

| Dècada | Mitjana | Mediana |
|---|---|---|
| 1950 | 9,9 | 7 |
| 1960 | 7,6 | 7,5 |
| 1970 | 3,2 | 1 |
| 1980 | 7,8 | 8,5 |
| 1990 | 13,1 | 12 |
| 2000 | 18,4 | 15 |
| 2010 | 22,1 | 22,5 |
| 2020 (6 anys) | 34,3 | 32,5 |

**Interpretació:** en el període 1950–1979 un estiu "típic" té 7 nits tropicals o menys; a la dècada del 2010, **22** (tres vegades més); als primers sis anys de la dècada de 2020, **més de 30**. Fixa't també que mitjana i mediana **s'acosten** quan la distribució és més simètrica (2010s: 22,1 i 22,5) i s'allunyen quan hi ha un estiu extrem (2000s: 18,4 i 15; el 2003 va tenir 42 nits).

### Pas 7 — Mitjana de dades agrupades

Amb dades en intervals, no coneixem els valors exactes: fem servir la **marca de classe** $m_i$ de cada interval (Bloc 3):

$$\bar{x} \approx \frac{\sum m_i \cdot n_i}{N}$$

Ho fem per a la `TN` de les nits d'estiu 2020–2025.

1. Crea una pestanya `estiu_2020` amb la `TN` d'aquests anys:

    ```
    =FILTRA(Dades!F2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9) * (Dades!A2:A27760>=2020))
    ```

2. En una pestanya nova, construeix la taula d'intervals tal com vas fer a l'Activitat 7: a la columna A, les marques de classe (5, 7, 9, ..., 25); a la B, els límits superiors "restats" (5,9; 7,9; ...; 25,9, que imiten els intervals `[a, b)` de 2 ºC entre 4 i 26); i a la C2:

    ```
    =FREQÜÈNCIA(estiu_2020!A:A; B2:B12)
    ```

3. Mitjana agrupada i mitjana real:

    ```
    =SUMAPRODUCTE(A2:A12; C2:C12) / SUMA(C2:C12)
    =MITJANA(estiu_2020!A:A)
    ```

Resultat: la mitjana agrupada és 18,42 i la mitjana real és 18,11.

**Explicació:** la columna A són les marques de classe ($m_i$) i la C les freqüències ($n_i$). La mitjana agrupada (18,42) és una **aproximació**: sobreestima una mica la real (18,11) perquè suposem que tots els valors d'un interval valen el centre. Si tenim les dades originals, **sempre** és preferible `MITJANA`; l'agrupada és el que ens quedaria si només tinguéssim la taula (com en un article o un informe).

La mediana exacta és `=MEDIANA(estiu_2020!A:A)` = 18,5 ºC. A partir de la taula, l'interval mediana és `[18,20)`: és el primer en què la freqüència acumulada passa el 50% (278 nits per sota de 18, 526 per sota de 20; necessitem 366). Pots comprovar-ho afegint una columna D de freqüències acumulades, amb `=SUMA($C$2:C2)` arrossegada cap avall.

## Per practicar

a) Calcula la mitjana, la mediana i la moda de les nits tropicals de la dècada de **1970** (3,2 / 1 / ?). Per què la moda és molt més baixa que a la dècada de 2010?

b) Quina de les tres mesures descriu millor "un estiu típic" de la dècada de 2000? Argumenta-ho tenint en compte el 2003 (42 nits).

c) Calcula la mitjana de `TN` d'estiu per a la dècada de **1950** i la de **2020**, primer amb `MITJANA` i després amb marques de classe. Quin és l'error de l'aproximació en cada cas?

d) La mitjana de la precipitació diària (`PPT`) a Nulles és molt baixa perquè la majoria de dies no plou (`PPT = 0`). Calcula `=MITJANA(Dades!D2:D27760)` i `=MEDIANA(Dades!D2:D27760)`. Què et diu la comparació?

## Resum de l'activitat

- Hem calculat **mitjana**, **mediana** i **moda** a partir de la taula de freqüències i amb les funcions de Sheets (`MITJANA`, `MEDIANA`, `MODA`, `SUMAPRODUCTE`).
- Hem vist que **mitjana > mediana** indica una cua cap a la dreta (nits tropicals per any) i que **mitjana < mediana** indica una cua cap a l'esquerra (TN d'estiu).
- Hem comprovat que la **mediana és robusta** i la **mitjana és sensible** a un valor extrem.
- La mitjana de dades agrupades és una **aproximació** (18,42 vs 18,11).
- Un estiu "típic" a Nulles ha passat de ~7 nits tropicals (1950–1979) a ~22 (dècada de 2010).

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 8 amb R](../r/08_centralitat_mitjana_mediana_moda.md).

**Següent pas (Activitat 9):** una mitjana no ho explica tot. Quin és el **marge de variació** al voltant seu? Passem a les mesures de **dispersió**.
