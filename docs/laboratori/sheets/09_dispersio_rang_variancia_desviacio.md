# Activitat 9 — Dispersió: rang, variància i desviació típica

*Laboratori · Google Sheets · Relacionat amb [Bloc 4 — Mesures de dispersió](../../teoria/04_desviacio_tipica.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat9_Dispersio_Rang_Variancia_Desviacio_Sheets.pdf){ .md-button }

## Context

A l'Activitat 8 hem dit que un estiu "típic" de la dècada de 2010 té uns 22 nits tropicals. Però dues dècades poden tenir **la mateixa mitjana** i ser molt diferents: en una, tots els estius s'assemblen; en l'altra, uns són freds i uns altres extrems. Una mitjana, sola, **amaga** aquesta diferència. Necessitem un segon número que digui **com de dispersos són els valors al voltant del centre**: una **mesura de dispersió**.

Al Bloc 4 hem vist el **rang** (màxim − mínim), la **variància** $s^2$ i la **desviació típica** $s$, i el teorema de **Txebixev**, que ens diu quina proporció de dades hi ha, com a mínim, dins de $\pm 2s$ i $\pm 3s$ de la mitjana. En aquesta activitat ho aplicarem a dues variables del nostre projecte:

- **Nits tropicals per estiu** (76 valors, una per any): molt variable.
- **`TN` de totes les nits d'estiu** (1.220 per dècada): molt més estable.

La pregunta de fons: *el clima de Nulles no només s'ha escalfat, sinó que també s'ha fet més "imprevisible"?*

## Objectius

- Calcular el **rang**, la **variància** i la **desviació típica** amb Google Sheets: primer pas a pas (amb un exemple petit) i després amb les funcions `MAX`, `MIN`, `VAR.P` i `DESVEST.P`.
- Entendre la diferència entre les funcions que acaben en `.P` (divisor `n`, les del curs) i les que acaben en `.S` (divisor `n−1`).
- Comparar la dispersió entre **dècades**.
- Aplicar **Txebixev** i comprovar-ne el compliment amb dades reals.
- Conèixer què pot fer Sheets, i què no, per **veure** la dispersió en un gràfic.

## Treballem amb Google Sheets

Partim de les dades de l'Activitat 0: la pestanya `Dades` conté les columnes ANY (A), MES (B), DIA (C), PPT (D), TX (E) i TN (F), amb la capçalera a la fila 1.

### Pas 0 — Preparació

Com a l'Activitat 8: crea una pestanya `anual`. Escriu els anys 1950–2025 a la columna A (files 2–77). A la columna B, les nits tropicals de cada estiu:

```
=COMPTA.SI.CONJ(Dades!A:A; A2; Dades!B:B; ">=6"; Dades!B:B; "<=9"; Dades!F:F; ">=20")
```

I a la columna C, la dècada de cada any:

```
=ENT(A2/10)*10
```

**Explicació:** la fórmula de la columna B compta les files on l'any és A2, el mes és entre 6 i 9 (dos criteris sobre la mateixa columna) i `TN ≥ 20`. Obtindràs els 76 valors. Si el teu Sheets està en anglès, la funció és `COUNTIFS`. La columna C dona, per exemple, 2000 per a qualsevol any de 2000 a 2009.

Més endavant també necessitarem la dècada de cada **nit**. A la pestanya `Dades`, escriu a la cel·la G1 el text `DECADA` i a la G2:

```
=ENT(A2/10)*10
```

Arrossega la fórmula fins a l'última fila de dades.

### Pas 1 — El rang

```
=MAX(B2:B77) - MIN(B2:B77)
```

**Explicació:** `MAX` i `MIN` donen el valor més gran i el més petit (també els pots calcular per separat). Les nits tropicals per estiu van de **0 a 47**: rang = 47.

El rang és fàcil, però **depèn només de dos valors**, els extrems: un únic estiu atípic el canvia. Per això en busquem de millors.

### Pas 2 — Variància i desviació típica, pas a pas

Fem el càlcul pas a pas amb un conjunt petit: les nits tropicals dels **sis estius de 2020–2025**: 21, 29, 36, 45, 28, 47 (són els valors de les cel·les B72:B77 de la pestanya `anual`).

Escriu els sis valors a les cel·les E2:E7. A continuació:

```
=MITJANA($E$2:$E$7)
=E2-MITJANA($E$2:$E$7)
=F2^2
```

La primera fórmula la poses en una cel·la lliure (dona 34,33). La segona va a F2 i la tercera a G2; arrossega-les fins a la fila 7. A sota de les columnes F i G escriu:

```
=SUMA(F2:F7)
=SUMA(G2:G7)
=G8/6
=ARREL(G9)
```

Les dues primeres van a F8 i G8 (donen 0 i 523,33), la tercera a G9 (variància) i la quarta a G10 (desviació típica). Has d'obtenir 87,22 i 9,34.

**Explicació, columna a columna:**

| Estiu | $x_i$ | $x_i - \bar{x}$ | $(x_i - \bar{x})^2$ |
|---|---|---|---|
| 2020 | 21 | −13,33 | 177,78 |
| 2021 | 29 | −5,33 | 28,44 |
| 2022 | 36 | 1,67 | 2,78 |
| 2023 | 45 | 10,67 | 113,78 |
| 2024 | 28 | −6,33 | 40,11 |
| 2025 | 47 | 12,67 | 160,44 |
| **Suma** | | **0** | **523,33** |

- A la columna F restem la mitjana a **cada** valor. Les desviacions sumen **0** (la mitjana és el punt d'equilibri); per això no podem usar-les directament: les elevem al **quadrat** (columna G, amb l'operador `^`) perquè no es cancel·lin. Pot ser que Sheets mostri a `F8` un número molt proper a 0 en lloc d'un 0 exacte: és un efecte dels arrodoniments interns del càlcul.
- Variància $s^2 = \dfrac{\sum (x_i-\bar{x})^2}{n} = \dfrac{523{,}33}{6} = 87{,}22$.
- Desviació típica $s = \sqrt{s^2} = 9{,}34$ nits tropicals. És en les **mateixes unitats** que les dades (nits), cosa que la variància (nits²) no té. Per això s'interpreta $s$ com "una desviació habitual respecte a la mitjana".

Ara comprova-ho amb les funcions que ja existeixen:

```
=VAR.P(E2:E7)
=DESVEST.P(E2:E7)
```

Han de coincidir amb 87,22 i 9,34.

!!! note "Quina versió de la funció? `.P` o `.S`"

    Sheets té dues versions de la variància i de la desviació típica:

    - `VAR.P` i `DESVEST.P` (la **P** és de "població") divideixen per **`n`**. Són les del curs (Bloc 4).
    - `VAR.S` i `DESVEST.S` (la **S** és de "mostra"; també `DESVEST`) divideixen per **`n − 1`**.

    Per als sis valors anteriors, `DESVEST.P` dona 9,34 i `DESVEST.S` dona 10,23: **no coincideixen**. Al curs fem servir sempre la que acaba en `.P`.

    Quan `n` és gran la diferència desapareix: amb les 1.220 `TN` d'una dècada surt 2,650 vs 2,651. Per això, amb pocs valors (com els sis anys de la dècada de 2020) ens importa molt quina fórmula fem servir; amb molts, no.

### Pas 3 — La dispersió de tot el conjunt

```
=MITJANA(B2:B77)
=DESVEST.P(B2:B77)
=VAR.P(B2:B77)
```

**Explicació:** donen 13,51 (mitjana), 11,00 (desviació típica) i 121 (variància).

**Interpretació:** la desviació típica (11 nits) és comparable a la mitjana (13,5): els estius són **molt diferents entre si**. Amb dades tan dispersides, la mitjana és una descripció pobra d'un estiu concret.

### Pas 4 — Per dècades

Fes una taula nova a la pestanya `anual`: les dècades 1950, 1960, ..., 2020 a les cel·les I2:I9. Escriu les fórmules següents a la fila 2 i arrossega-les cap avall:

```
=MITJANA.SI($C$2:$C$77; I2; $B$2:$B$77)
=DESVEST.P(FILTRA($B$2:$B$77; $C$2:$C$77=I2))
=MIN(FILTRA($B$2:$B$77; $C$2:$C$77=I2))
=MAX(FILTRA($B$2:$B$77; $C$2:$C$77=I2))
```

Posa-les a les columnes J (mitjana), K (desviació típica), L (mínim) i M (màxim). El rang de cada dècada és la diferència M − L.

**Explicació:** `FILTRA` agafa només les nits tropicals dels anys de la dècada indicada, i `DESVEST.P`, `MIN` i `MAX` en calculen la desviació, el mínim i el màxim. Per exemple, per a la dècada de 2000, `DESVEST.P` dona 11,14. Resultats:

| Dècada | Mitjana | Desv. típica (`DESVEST.P`) | Rang |
|---|---|---|---|
| 1950 | 9,9 | 7,24 | 0–23 |
| 1960 | 7,6 | 4,43 | 2–15 |
| 1970 | 3,2 | 3,63 | 0–9 |
| 1980 | 7,8 | 4,94 | 0–16 |
| 1990 | 13,1 | 7,62 | 2–28 |
| 2000 | 18,4 | 11,14 | 5–42 |
| 2010 | 22,1 | 5,56 | 12–31 |
| 2020 (6 anys) | 34,3 | 9,34 | 21–47 |

Fes-ne un gràfic de columnes amb la desviació típica de cada dècada (com a l'Activitat 5).

**Interpretació:** la dispersió **no puja de manera ordenada** com la mitjana. La dècada del 2000 és la més dispersa (`s` = 11,1: va tenir estius de 5 i de 42 nits), mentre que la de 2010 és sorprenentment regular (`s` = 5,6: tots els estius entre 12 i 31). **Una mitjana alta no implica una dispersió alta** (ni baixa): són dues informacions independents.

### Pas 5 — Veure la dispersió: què pot fer Sheets i què no

Per veure la dispersió sense resumir res, el millor és un gràfic on **cada estiu sigui un punt**, en una columna per dècada. Sheets no té un gràfic d'aquest tipus, però es pot aproximar amb un **gràfic de dispersió**:

1. Selecciona les columnes C (dècada) i B (nits tropicals) de la pestanya `anual`. Si no estan l'una al costat de l'altra, copia-les a dues columnes contigües, amb la dècada a l'esquerra.
2. Insereix un gràfic de tipus **Gràfic de dispersió**: l'eix X és la dècada i l'eix Y, les nits tropicals d'un estiu.
3. Si vols, afegeix una segona sèrie amb les mitjanes de la taula del Pas 4 (dècada a l'eix X i mitjana a l'eix Y), per distingir el centre de cada columna.

!!! note "Límits de Google Sheets en aquest pas"

    - Sheets **no té** un gràfic de punts agrupats per categoria amb desplaçament horitzontal aleatori de les dades (el que en diuen *jitter*). Els punts d'una mateixa dècada queden **alineats en una línia vertical**.
    - Quan dos estius de la mateixa dècada tenen el mateix nombre de nits tropicals, els dos punts es **superposen** i només se'n veu un. Per tant, el gràfic mostra bé l'**amplada** de cada columna (de quin mínim a quin màxim van els estius), però no mostra quants estius es repeteixen en un mateix valor.
    - L'aspecte és menys net que el d'un gràfic fet amb un programa estadístic específic: és una aproximació, no un gràfic equivalent.

**Què s'hi veu:** la columna del 2000 apareix molt "allargada" (estius de 5 fins a 42 nits) i la del 2010 més "compacta" (estius entre 12 i 31 nits).

### Pas 6 — Txebixev amb dades reals

El teorema de Txebixev (Bloc 4) assegura que, **sigui quina sigui la distribució**, almenys el **75%** de les dades és dins de $\bar{x} \pm 2s$ i almenys el **89%** dins de $\bar{x} \pm 3s$. Comprovem-ho. Escriu la mitjana a H1 i la desviació típica a H2:

```
=MITJANA(B2:B77)
=DESVEST.P(B2:B77)
```

L'interval $\bar{x} \pm 2s$ el pots escriure amb:

```
=H1-2*H2
=H1+2*H2
```

Donen −8,49 i 35,52. Ara comptem quants estius hi cauen:

```
=COMPTA.SI.CONJ(B2:B77; ">="&(H1-2*H2); B2:B77; "<="&(H1+2*H2)) / COMPTA(B2:B77)
=COMPTA.SI.CONJ(B2:B77; ">="&(H1-3*H2); B2:B77; "<="&(H1+3*H2)) / COMPTA(B2:B77)
```

**Explicació:** `">="&(H1-2*H2)` construeix el criteri com a text (`&` enganxa textos i números). La primera fórmula dona 72/76 = 94,7% i la segona 75/76 = 98,7%. Si ho vols veure com a percentatge, dona format de percentatge a la cel·la.

**Interpretació:** el teorema es compleix amb molt de marge: 94,7% ≥ 75% i 98,7% ≥ 89%. (Txebixev dona un mínim garantit; en distribucions "amb forma de campana" el percentatge real sol ser molt més alt.) Fixa't que l'interval $[-8{,}5;\ 35{,}5]$ inclou **valors negatius**, que són impossibles per a "nits": és un senyal que aquesta distribució és molt asimètrica.

### Pas 7 — La `TN` d'estiu: dispersió estable, mitjana creixent

Ara una variable molt menys dispersa: la temperatura mínima de **cada nit** d'estiu. A la pestanya `anual`, a la columna P, escriu les dècades 1950, ..., 2020 (P2:P9) i, a la fila 2, arrossega cap avall:

```
=MITJANA(FILTRA(Dades!$F$2:$F$27760; Dades!$G$2:$G$27760=P2; Dades!$B$2:$B$27760>=6; Dades!$B$2:$B$27760<=9))
=DESVEST.P(FILTRA(Dades!$F$2:$F$27760; Dades!$G$2:$G$27760=P2; Dades!$B$2:$B$27760>=6; Dades!$B$2:$B$27760<=9))
```

Posa-les a les columnes Q (mitjana) i R (desviació típica).

**Explicació:** `FILTRA` accepta diverses condicions i només deixa passar les files on es compleixen **totes**: la dècada és la de P2, el mes és com a mínim 6 i com a màxim 9. Ajusta el número de fila final (27760) al nombre real de files del teu full. Resultats:

| Dècada | Mitjana de TN | Desv. típica |
|---|---|---|
| 1950 | 16,35 | 2,65 |
| 1960 | 15,97 | 2,73 |
| 1970 | 15,41 | 2,56 |
| 1980 | 16,32 | 2,70 |
| 1990 | 16,43 | 2,87 |
| 2000 | 17,09 | 2,75 |
| 2010 | 17,27 | 2,82 |
| 2020 | 18,11 | 2,72 |

**Interpretació:** la mitjana puja uns 2,7 ºC (de 15,4 a 18,1) però la desviació típica **es manté entre 2,6 i 2,9 ºC**: la distribució s'ha **desplaçat** sense ensanxar-se. I això **explica per què les nits tropicals augmenten tan ràpid**: el llindar de 20 ºC és a la cua alta de la distribució, i un petit desplaçament del centre afecta molt els valors de la cua.

**Txebixev, també aquí.** Crea una pestanya nova, `tn1950`. A la cel·la A2 escriu:

```
=FILTRA(Dades!F2:F27760; Dades!G2:G27760=1950; Dades!B2:B27760>=6; Dades!B2:B27760<=9)
```

Sheets omple cap avall les 1.220 `TN` d'estiu de la dècada de 1950 (A2:A1221). Calcula la mitjana a C1 i la desviació típica a C2 (`=MITJANA(A2:A1221)` i `=DESVEST.P(A2:A1221)`; han de donar 16,35 i 2,65) i, després:

```
=COMPTA.SI.CONJ(A2:A1221; ">="&(C1-2*C2); A2:A1221; "<="&(C1+2*C2)) / COMPTA(A2:A1221)
=COMPTA.SI.CONJ(A2:A1221; ">="&(C1-3*C2); A2:A1221; "<="&(C1+3*C2)) / COMPTA(A2:A1221)
```

Surt 95,3% i 99,9%: molt per sobre dels mínims de Txebixev (75% i 89%), com era d'esperar en una distribució en forma de campana.

## Per practicar

a) Calcula `DESVEST.P` de les nits tropicals de la dècada de **1970** (3,63) i la de **1950** (7,24). Les mitjanes (3,2 i 9,9) són molt diferents; i la dispersió *relativa* ($s/\bar{x}$)? Aquest quocient, el **coeficient de variació**, permet comparar dispersions de dades amb mitjanes diferents. *(Reptiu: quin és més variable en termes relatius, el 1970 o el 1950?)*

b) Per què, a la dècada de 2020 (només 6 anys), `DESVEST.S` (10,23) i `DESVEST.P` (9,34) difereixen tant? Fes la mateixa comparació amb tots els 76 estius.

c) Calcula el rang de la `TN` d'estiu de cada dècada (amb `MAX(FILTRA(...)) - MIN(FILTRA(...))`). Té sentit comparar-los tenint en compte que la dècada de 2020 té 732 nits i les altres 1.220?

d) Comprova Txebixev amb la `TN` d'estiu de la dècada de 2010 (resultat esperat: 96,1% a $\pm 2s$ i 99,8% a $\pm 3s$).

## Resum de l'activitat

- Hem calculat el **rang**, la **variància** ($\sum (x-\bar{x})^2/n$) i la **desviació típica** pas a pas i amb funcions de Sheets (`MAX`, `MIN`, `VAR.P`, `DESVEST.P`).
- Hem vist que `VAR.P` i `DESVEST.P` (divisor `n`) coincideixen amb el curs, mentre que `VAR.S` i `DESVEST.S` divideixen per `n−1`.
- Hem comprovat que la **dispersió i la mitjana són informacions independents**: la dècada de 2010 té una mitjana alta i poca dispersió; la de 2000, una mitjana menor i molta dispersió.
- Hem vist que Sheets només pot aproximar el gràfic de "cada estiu és un punt": amb el gràfic de dispersió els punts es superposen.
- La `TN` d'estiu s'ha **desplaçat** (+2,7 ºC des de la dècada de 1970) però **no s'ha ensanxat** ($s$ ≈ 2,7 ºC): per això les nits tropicals augmenten tant.
- Hem comprovat el teorema de **Txebixev** amb dades reals.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 9 amb R](../r/09_dispersio_rang_variancia_desviacio.md).

**Següent pas (Activitat 10):** una altra manera de mesurar el centre i la dispersió sense dependre de la mitjana: els **percentils**, els **quartils** i el **diagrama de caixa (boxplot)**, per comparar dècades de manera visual.
