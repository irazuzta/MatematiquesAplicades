# Activitat 4 — Agrupar per dècades: com ha evolucionat el fenomen?

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat4_Agrupar_Decades_Sheets.pdf){ .md-button }

## Context

Ja sabem calcular, per a qualsevol subconjunt de dades, quantes nits tropicals hi ha hagut (Activitats 1–2) i com es distribueix la temperatura mínima en intervals (Activitat 3). Ara farem el pas que dona sentit a tot el projecte: en lloc de mirar un any concret o un període arbitrari, **agruparem totes les dades d'estiu (1950–2025) per dècades** i compararem-les entre si. Això ens permetrà respondre la pregunta de fons: *les nits tropicals, han anat a més al llarg dels darrers 75 anys a Nulles?*

Necessitarem, doncs, una nova variable: la **dècada** a la qual pertany cada any (1950, 1960, 1970... fins a 2020). No existeix directament a l'arxiu original —l'haurem de calcular a partir de `ANY`—, de la mateixa manera que a l'Activitat 1 vam calcular "nit tropical" a partir de `TN`.

## Objectius

- Calcular una nova variable, la **dècada**, a partir de `ANY`, fent servir un arrodoniment cap avall amb la funció `ENT`.
- Aprendre a fer servir les **taules dinàmiques** de Google Sheets, l'eina pensada per a resums del tipus "agrupa i calcula" (recomptes, sumes, mitjanes per grup).
- Construir la taula de freqüències final del projecte: nombre (i percentatge) de nits tropicals per dècada.
- Entendre per què, quan els grups no tenen la mateixa mida, cal comparar amb percentatges.

## Treballem amb Google Sheets

Partim del full amb les **dades d'estiu** (mesos 6 a 9, 1950–2025) que vas obtenir amb `FILTRA` a l'Activitat 2: 9.272 files, de la fila 2 a la fila 9273, amb les columnes `A` a `F` (`ANY`, `MES`, `DIA`, `PPT`, `TX`, `TN`).

### Pas 1 — Calcular les noves variables: `tropical` i `decada`

Afegim dues columnes noves, amb l'encapçalament `tropical` a `G1` i `decada` a `H1`.

A `G2`, la variable "nit tropical". Per poder sumar-la després, aquí la guardem com a **1** (nit tropical) o **0** (no ho és), en lloc de "Sí"/"No":

```
=SI(F2>=20; 1; 0)
```

A `H2`, la dècada:

```
=ENT(A2/10)*10
```

Arrossega les dues fórmules cap avall fins a l'última fila de dades (la 9273).

**Explicació:**

- `SI(F2>=20; 1; 0)`: com a l'Activitat 1, comprova si la temperatura mínima és de 20 ºC o més; si és així, retorna 1, i si no, 0. Amb aquesta codificació, **sumar** la columna dona directament el nombre de nits tropicals.
- `ENT(número)`: retorna la part sencera d'un número, arrodonint cap avall. Per exemple, `1987/10 = 198,7` i `ENT(198,7) = 198`.
- `ENT(A2/10)*10`: dividim l'any per 10, ens quedem amb la part sencera (perdem l'últim dígit) i tornem a multiplicar per 10 (recuperem el zero final). El resultat: `1987 → 198 → 1980`, `1953 → 1950`, `2024 → 2020`. És una tècnica aritmètica molt utilitzada per arrodonir cap avall a la desena, la centena, etc.

### Pas 2 — Resumir per grups: la taula dinàmica

Fins ara, a Sheets hem fet servir fórmules soltes (`COMPTA.SI`, `SI`, `FREQÜÈNCIA`, `FILTRA`). Per a un resum "agrupa per dècada i calcula", Sheets té una eina feta expressament per a això: la **taula dinàmica**.

1. Selecciona tot el rang de dades (columnes `A` a `H`, amb els encapçalaments) i vés a **Inserir → Taula dinàmica**.
2. A la finestra de configuració:
   - **Files**: arrossega-hi el camp `decada`.
   - **Valors**: arrossega-hi el camp `tropical` **dues vegades**: un cop configurat com **RECOMPTE** (per obtenir el total de nits registrades a la dècada) i un altre cop configurat com **SUMA** (com que `tropical` és una columna d'1 i 0, sumar-la dona directament el nombre de nits tropicals).

El resultat és una taula petita, amb una fila per dècada i dues columnes de resum: el nombre total de nits d'estiu registrades (RECOMPTE) i el nombre de nits tropicals (SUMA).

Necessitem el RECOMPTE perquè, com veurem a la taula final amb la dècada de 2020, **no totes les dècades tenen el mateix nombre d'anys**: 1950–2019 en tenen 10 cadascuna, però 2020–2025 només en té 6 (encara no ha acabat!). Per això, per poder comparar dècades de manera justa, cal fer servir el **percentatge** i no el nombre absolut de nits tropicals.

La taula dinàmica actualitza automàticament els resultats si canvien les dades d'origen, sense que hagis de tornar a escriure cap fórmula: aquesta és la seva gran avantatge respecte a construir-ho tot amb `COMPTA.SI` fila a fila.

### Pas 3 — Calcular el percentatge

Afegeix una columna de fórmula al costat de la taula dinàmica per calcular el percentatge: la SUMA dividida pel RECOMPTE, multiplicat per 100.

```
=ARRODONEIX(100 * (cel·la de la SUMA) / (cel·la del RECOMPTE); 2)
```

(Substitueix els dos parèntesis per les cel·les corresponents de la fila de cada dècada. `ARRODONEIX(valor; 2)` arrodoneix el resultat a 2 decimals; també pots deixar el valor sense arrodonir i donar-li format de 2 decimals.)

## La taula completa: nits tropicals per dècada (estiu, 1950–2025)

| Dècada | Anys inclosos | n total de nits d'estiu | $n_i$ (nits tropicals) | $f_i$ (%) |
|---|---|---|---|---|
| 1950 | 1950–1959 (10 anys) | 1.220 | 99 | 8,11% |
| 1960 | 1960–1969 (10 anys) | 1.220 | 76 | 6,23% |
| 1970 | 1970–1979 (10 anys) | 1.220 | 32 | 2,62% |
| 1980 | 1980–1989 (10 anys) | 1.220 | 78 | 6,39% |
| 1990 | 1990–1999 (10 anys) | 1.220 | 131 | 10,74% |
| 2000 | 2000–2009 (10 anys) | 1.220 | 184 | 15,08% |
| 2010 | 2010–2019 (10 anys) | 1.220 | 221 | 18,11% |
| 2020 | 2020–2025 (**només 6 anys**) | 732 | 206 | 28,14% |

**Interpretació:** el percentatge de nits tropicals a l'estiu passa d'un 8,11% a la dècada de 1950 a un 28,14% en el que portem de la dècada de 2020: **més del triple**. La tendència no és perfectament monòtona (fixa't que la dècada de 1970 té el valor més baix de tota la sèrie, per sota fins i tot de la de 1960), però la direcció general, especialment a partir de 1990, és clarament ascendent.

**Advertència metodològica important:** la dècada de 2020 només té 6 anys (2020–2025) enfront dels 10 de la resta. Justament per això hem calculat sempre el **percentatge** ($f_i$) i no el nombre absolut: comparar 206 nits (6 anys) amb 221 nits (10 anys) seria enganyós, però comparar 28,14% amb 18,11% sí que és una comparació justa. Aquest és un exemple real de per què, en estadística, gairebé sempre és més honest treballar amb freqüències relatives que amb absolutes quan els grups no tenen la mateixa mida.

## Per practicar

a) A la taula dinàmica, afegeix també la temperatura mínima **mitjana** de cada dècada: arrossega-hi el camp `TN` a **Valors** i resumeix-lo com a **MITJANA**. La tendència que observes és coherent amb la taula de percentatges de nits tropicals?

b) Per què creus que NO té sentit calcular la freqüència absoluta **acumulada** ($N_i$) en aquesta taula (dècada rere dècada)? *Pista: pensa en què representaria "acumular" nits tropicals d'una dècada a la següent.*

## Resum de l'activitat

- Hem calculat una nova variable, la **dècada**, amb `ENT(A2/10)*10`.
- Hem construït la taula de freqüències final del projecte: percentatge de nits tropicals per dècada, de 1950 a 2025.
- Hem après per què cal comparar amb **percentatges** i no amb valors absoluts quan els grups (aquí, les dècades) no tenen la mateixa mida.
- Hem introduït la **taula dinàmica** com a eina natural per a aquest tipus de resum agrupat (recompte, suma, mitjana per grup).

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 4 amb R](../r/04_agrupar_decades.md).

**Següent pas (Activitat 5):** representarem aquesta taula amb el nostre primer gràfic (un diagrama de barres), tancant el cicle "dades → taula → gràfic" amb què hem començat el curs.
