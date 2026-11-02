# Activitat 3 — La temperatura mínima amb intervals

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat3_Taula_Intervals_Sheets.pdf){ .md-button }

## Context

Fins ara hem reduït la temperatura mínima (`TN`) a una variable dicotòmica (nit tropical: Sí/No). Això és útil per contar quantes nits superen els 20 ºC, però ens fa perdre molta informació: no és el mateix una nit de 20,1 ºC que una de 24,5 ºC, i totes dues compten igual com a "Sí".

En aquesta activitat tornarem a `TN` tal com és: una **variable quantitativa contínua**. Com vam veure al Bloc 1 amb l'exemple de les alçades dels 30 alumnes, quan una variable és contínua **no té sentit fer una fila per cada valor exacte** (gairebé cada nit té una TN lleugerament diferent de les altres): cal **agrupar en intervals**.

Per tenir un conjunt de dades manejable i recent, en aquesta activitat treballarem amb **les nits d'estiu del període 2020–2025** (6 anys × 122 nits = 732 nits en total), el mateix subconjunt que vam obtenir filtrant a l'Activitat 2 (però ara afegint també un filtre per anys).

## Objectius

- Repassar i aplicar els conceptes del Bloc 1 sobre taules amb intervals: **amplitud**, **límits [a, b)** i **marca de classe**.
- Construir, amb Google Sheets, una taula de freqüències amb intervals per a la variable `TN` (nits d'estiu 2020–2025).
- Introduir la funció `FREQÜÈNCIA` de Google Sheets (una fórmula matricial, diferent de les que hem vist fins ara) i entendre quin conveni d'intervals fa servir.

## Treballem amb Google Sheets

Partim de les dades que ja vas importar a l'Activitat 0: les columnes `A` a `F` són `ANY`, `MES`, `DIA`, `PPT`, `TX` i `TN`.

### Pas 1 — Preparar el subconjunt de dades

Amb `FILTRA` (ja el vam veure a l'Activitat 2), ara amb dues condicions combinades amb `*`: el producte només val 1 —"cert"— si totes dues comparacions valen 1 alhora, és a dir, l'any ha de ser 2020 o posterior **i** el mes ha de ser un dels quatre d'estiu.

```
=FILTRA(A2:F27760; (A2:A27760>=2020) * ((B2:B27760=6)+(B2:B27760=7)+(B2:B27760=8)+(B2:B27760=9)))
```

Escriu la fórmula a la cel·la `A2` d'un full nou, amb les cel·les de sota i de la dreta buides. Si les dades són en un altre full, davant de cada rang indica'n el nom (per exemple, `dades!A2:F27760`). Copia també els encapçalaments a la fila 1 del full nou.

Hauries d'obtenir **732** files, de la fila 2 a la fila 733; la temperatura mínima (`TN`) és a la columna `F`. Comprova-ho amb:

```
=COMPTA(F2:F733)
```

### Pas 2 — Triar els intervals

Igual que al Bloc 1 (recorda l'exemple de les alçades, intervals de 5 cm des de 155 cm), hem de triar una **amplitud** i un **punt de partida** que cobreixi tot el rang observat. Per saber quin és, calcula el mínim i el màxim de `TN`:

```
=MIN(F2:F733)
=MAX(F2:F733)
```

En aquest període, `MIN` dona 8,5 ºC i `MAX` dona 24,5 ºC, així que ja podem triar uns límits d'interval que ho cobreixin tot. Per a la temperatura mínima d'estiu, uns intervals raonables són d'**amplitud 2 ºC**, començant a **8 ºC** (per sota del valor mínim observat):

$$[8,10),\ [10,12),\ [12,14),\ [14,16),\ [16,18),\ [18,20),\ [20,22),\ [22,24),\ [24,26)$$

Fixa't que l'interval $[20,22)$ és exactament el que separa les nits tropicals (TN ≥ 20) de les que no ho són: la línia divisòria de la nostra variable dicotòmica de les Activitats 1 i 2 coincideix amb un límit d'interval, cosa que no és casualitat: hem triat l'amplitud i el punt de partida precisament perquè fos així.

!!! note "Compte: els intervals han de cobrir tot el rang de dades"

    Si tries un punt de partida per sobre del valor mínim real (per exemple,
    començar a 14 ºC quan el `MIN` del Pas 2 diu que hi ha nits de fins a 8,5
    ºC), la funció `FREQÜÈNCIA` no deixa les dades fora, però les agrupa **sense avisar**:
    tots els valors inferiors al primer límit es compten dins del primer interval, i
    els valors per sobre de l'últim límit van a una cel·la addicional al final del
    resultat. El resultat és una taula que sembla correcta —perquè les categories
    tenen bon aspecte— però en què el primer interval inclou nits que no li
    pertanyen. Per això el primer pas sempre ha de ser mirar el mínim i el màxim de
    les dades *abans* de triar els límits dels intervals.

### Pas 3 — La funció `FREQÜÈNCIA`

A diferència de `COMPTA.SI` (que aplicàvem un cop per cada categoria), `FREQÜÈNCIA` calcula **totes les freqüències d'un cop**, a partir dels límits superiors dels intervals. És una fórmula una mica especial: és una **fórmula matricial** (retorna diversos resultats alhora, un per fila).

```
=FREQÜÈNCIA(F2:F733; {9,9;11,9;13,9;15,9;17,9;19,9;21,9;23,9;25,9})
```

Escriu la fórmula en una cel·la lliure, amb les cel·les de sota buides, i prem Enter: Sheets omple automàticament les cel·les de sota, una per cada interval. (També pots prémer **Ctrl+Maj+Enter**, que indica a Sheets que és una fórmula matricial.)

**Explicació:**

- `FREQÜÈNCIA(dades; límits)`: compta, per a cada límit de la llista, quants valors de `dades` són **més grans que el límit anterior i menors o iguals que aquest**. És a dir, fa servir el conveni $(a, b]$, tancat per la dreta, i no el conveni $[a, b)$ del Bloc 1. Com que les nostres temperatures tenen un sol decimal, molts valors cauen exactament sobre un límit (per exemple, hi ha 55 nits amb TN = 20,0 ºC) i la diferència de conveni **sí que canvia els recomptes** (vegeu l'advertència després de la taula).
- Per obtenir els recomptes dels intervals $[a, b)$ del Bloc 1, fem servir com a límits els valors dels límits superiors menys 0,1 (9,9; 11,9; …; 25,9), ja que, amb un sol decimal, $x<10$ equival a $x\le 9{,}9$.
- `{9,9;11,9;13,9;15,9;17,9;19,9;21,9;23,9;25,9}`: una manera d'escriure directament una llista de valors dins la fórmula, sense necessitat d'una columna auxiliar (els punts i coma separen els valors, i la coma és el separador decimal).
- El resultat té **una cel·la més** que intervals: l'última compta els valors superiors a l'últim límit (aquí és 0, perquè el màxim és 24,5 ºC).

### Pas 4 — Completar la taula

Amb la columna de $n_i$ que dona `FREQÜÈNCIA`, afegeix-hi:

- la **marca de classe** de cada interval: el punt mitjà entre els seus dos límits (9, 11, 13, …, 25);
- la **freqüència relativa** $f_i$: divideix cada $n_i$ pel total de nits (732, que també pots obtenir amb `COMPTA`);
- el percentatge: multiplica $f_i$ per 100.

## La taula completa (nits d'estiu, 2020–2025, n = 732)

Amb `FREQÜÈNCIA` i els límits 9,9; 11,9; …; 25,9, hauries d'arribar a aquesta taula:

| Interval | Marca de classe | $n_i$ | $f_i$ | $f_i$ (%) |
|---|---|---|---|---|
| [8, 10) | 9 | 5 | 0,007 | 0,7% |
| [10, 12) | 11 | 11 | 0,015 | 1,5% |
| [12, 14) | 13 | 31 | 0,042 | 4,2% |
| [14, 16) | 15 | 95 | 0,130 | 13,0% |
| [16, 18) | 17 | 136 | 0,186 | 18,6% |
| [18, 20) | 19 | 248 | 0,339 | 33,9% |
| [20, 22) | 21 | 139 | 0,190 | 19,0% |
| [22, 24) | 23 | 65 | 0,089 | 8,9% |
| [24, 26) | 25 | 2 | 0,003 | 0,3% |
| **Total** | — | **732** | **1,00** | **100%** |

**Interpretació:** l'interval més freqüent és $[18,20)$, just per sota del llindar de nit tropical: és a dir, moltíssimes nits d'estiu recents s'hi acosten sense arribar-hi. Si sumem els tres intervals a partir de 20 ºC (139 + 65 + 2 = 206 nits), recuperem exactament el nombre de nits tropicals del període 2020–2025 que ja coneixíem per l'enfocament dicotòmic —una bona manera de comprovar que els dos mètodes són coherents entre si. Fixa't també que els tres intervals més freds de tot el període (per sota de 14 ºC, és a dir, $[8,10)$, $[10,12)$ i $[12,14)$) només sumen 47 nits: són poques, però un conjunt d'intervals que no les cobrís les hauria fet desaparèixer silenciosament de la taula, en comptes de mostrar-les com el que són —nits d'estiu, però fresques.

!!! warning "Compte: `FREQÜÈNCIA` no dona exactament aquesta taula"

    Amb els límits `{10;12;…;26}`, `FREQÜÈNCIA` fa servir el conveni $(a, b]$ i els recomptes
    surten diferents: 9, 12, 37, 124, 173, 226, 120, 30 i 1 (en lloc de 5, 11, 31, 95,
    136, 248, 139, 65 i 2). Per exemple, les 55 nits amb TN = 20,0 ºC (que sí que són
    tropicals) queden a l'interval $(18,20]$ i no a $[20,22)$; amb `FREQÜÈNCIA` només
    se'n comptarien 151 de tropicals, no 206. Com que `TN` té un sol decimal, per
    obtenir els mateixos recomptes que amb els intervals $[a,b)$ pots fer servir com a límits els
    valors menys 0,1 (9,9; 11,9; …; 25,9), ja que $x<10$ equival a $x\le 9{,}9$.

## Per practicar

a) Calcula la freqüència absoluta acumulada ($N_i$) i la relativa acumulada ($F_i$) de la taula anterior. Quin percentatge de nits d'estiu (2020–2025) va tenir una TN inferior a 20 ºC? *Pista: una suma acumulada es pot fer amb un rang que creix en arrossegar la fórmula cap avall, per exemple `=SUMA($C$2:C2)` si els $n_i$ són a la columna `C`.*

b) Per què la marca de classe de l'interval $[8,10)$ és 9 i no 8 o 10? Repassa la definició del Bloc 1 si cal.

c) Si en comptes d'amplitud 2 haguéssim triat amplitud 5 (com a l'exemple de les alçades del Bloc 1), quants intervals ens quedarien, aproximadament, per cobrir el rang de `TN` d'aquest període? Prova-ho amb `FREQÜÈNCIA` i els límits `{9,9;14,9;19,9;24,9;29,9}` (intervals $[5,10)$, $[10,15)$, …, $[25,30)$; fixa't que el punt de partida, 5, torna a quedar per sota del mínim real, 8,5 ºC, pel mateix motiu explicat al Pas 2).

## Resum de l'activitat

- Hem après a construir una taula de freqüències **amb intervals** per a una variable contínua, aplicant els conceptes del Bloc 1 (amplitud, límits $[a,b)$, marca de classe) sobre dades reals.
- Hem fet servir la fórmula matricial `FREQÜÈNCIA`, que calcula totes les freqüències d'un sol cop, i hem vist que treballa amb intervals $(a,b]$: per obtenir els intervals $[a,b)$ cal restar 0,1 als límits.
- Hem comprovat que l'enfocament amb intervals i l'enfocament dicotòmic (Activitats 1–2) són coherents: sumant els intervals a partir de 20 ºC recuperem el recompte de nits tropicals.
- Hem après per què els intervals han de cobrir sempre tot el rang observat (mirar `MIN` i `MAX` abans de triar els límits), per no deformar la taula sense adonar-nos-en.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 3 amb R](../r/03_taula_intervals.md).

**Següent pas (Activitat 4):** agruparem les dades per **dècada** (no només per any concret) i compararem com ha evolucionat el nombre de nits tropicals al llarg de tota la sèrie 1950–2025.
