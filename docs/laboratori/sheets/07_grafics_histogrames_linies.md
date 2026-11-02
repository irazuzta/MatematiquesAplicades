# Activitat 7 — Gràfics II: histogrames, polígons i línies

*Laboratori · Google Sheets · Relacionat amb [Bloc 2 — Representacions gràfiques](../../teoria/02_representacions_grafiques.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat7_Grafics_II_Histogrames_Linies_Sheets.pdf){ .md-button }

## Context

A l'Activitat 6 hem representat una variable qualitativa (el mes). Ara tornem a la temperatura mínima `TN`, que és una **variable quantitativa contínua**, i a la qual (Activitat 3) ja vam aplicar una taula d'intervals. El gràfic que correspon a una taula d'intervals és l'**histograma**: barres **enganxades** (perquè els intervals no tenen buits entre ells) on l'**àrea** representa la freqüència.

Aquest cop farem una pregunta més ambiciosa: *com és la distribució de `TN` a les nits d'estiu, i s'ha desplaçat entre la dècada de 1950 i la de 2010?* Per respondre-la:

- compararem **dos histogrames** (1950s i 2010s) amb **la mateixa escala**,
- els resumirem amb dos **polígons de freqüències** superposats,
- i acabarem amb **gràfics de línies** (sèries temporals) per veure l'evolució any rere any.

## Objectius

- Construir un **histograma** amb el gràfic d'histograma de Google Sheets i entendre el paper dels límits d'interval.
- Comparar dues distribucions amb la mateixa escala vertical.
- Construir la **taula d'intervals** amb `FREQÜÈNCIA` i, a partir de les marques de classe, un **polígon de freqüències**.
- Fer **gràfics de línies** per a una sèrie temporal (any a any).
- Saber què fa el gràfic d'histograma per si sol i què cal fer a mà.

## Treballem amb Google Sheets

Partim de les dades de l'Activitat 0 (pestanya `Dades`, amb les columnes ANY, MES, DIA, PPT, TX i TN).

### Pas 0 — Preparació

Necessitem tres pestanyes amb les nits d'estiu (mesos 6 a 9). Si encara no tens la pestanya `estiu` (Activitat 6), crea-la amb:

```
=FILTRA(Dades!A2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9))
```

Per separar les dècades, crea dues pestanyes més amb `FILTRA` i la condició d'any. La primera (pots anomenar-la `estiu_1950`):

```
=FILTRA(Dades!F2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9) * (Dades!A2:A27760>=1950) * (Dades!A2:A27760<=1959))
```

La segona (`estiu_2010`) és la mateixa fórmula amb `>=2010` i `<=2019`. Cada una dona una columna de 1.220 valors de `TN`.

**Explicació:** `FILTRA` retorna només les files que compleixen les condicions. Aquí multipliquem condicions (`*`), de manera que una fila es manté només si **totes** són certes. Com que a la fórmula hem triat només la columna `F` (`TN`), el resultat és una llista de números, que és el que necessita el gràfic d'histograma.

### Pas 1 — Histograma amb el gràfic d'histograma

1. Selecciona la columna de TN de la dècada de 1950 (pestanya `estiu_1950`) → **Inserir → Gràfic**.
2. A **Tipus de gràfic** tria **Histograma**.
3. A **Personalitza → Histograma**, posa **Mida del segment = 2**, **Valor mínim = 4** i **Valor màxim = 26**.
4. Afegeix títol i noms d'eixos.

**Explicació:** l'histograma compta quants valors cauen dins de cada interval i dibuixa una barra per interval. Amb mida del segment 2, mínim 4 i màxim 26 obtenim onze intervals d'amplada 2 ºC (de 4 a 6, de 6 a 8, ..., de 24 a 26).

Repeteix-ho per a la dècada de 2010. **Atenció:** Sheets decideix l'escala vertical automàticament. Perquè la comparació sigui honesta, fixa el mateix màxim als dos gràfics a **Personalitza → Eix vertical**. Si les escales són diferents, la comparació visual pot induir a error.

!!! note "Nota"

    Aquest gràfic no et permet triar si l'interval és `[a, b)` o `(a, b]`. Si necessites control exacte, construeix la taula a mà amb `FREQÜÈNCIA` (pas següent) i fes un gràfic de columnes.

**Interpretació:** la forma dels dos histogrames és semblant (una "campana" una mica asimètrica per l'esquerra), però el **centre s'ha desplaçat cap a la dreta**: l'interval més freqüent passa de `[16,18)` (1950s) a `[18,20)` (2010s).

### Pas 2 — Taula d'intervals amb `FREQÜÈNCIA`

L'histograma és una taula d'intervals dibuixada. Si volem la taula amb números, i amb el control exacte dels límits, la fem amb `FREQÜÈNCIA`.

Volem intervals de la forma `[a, b)`: el límit inferior pertany a l'interval i el superior no. Així el límit de 20 ºC pertany a l'interval `[20, 22)` i les nits tropicals (`TN ≥ 20`) queden separades de les que no ho són. Però `FREQÜÈNCIA` fa servir el conveni `(a, b]`. Per imitar `[a, b)` restem 0,1 als límits superiors, ja que les temperatures tenen un decimal.

1. Escriu a la columna A les **marques de classe** (5, 7, 9, ..., 25) i a la B els **límits superiors "restats"**: 5,9; 7,9; 9,9; ...; 25,9 (és a dir, el límit de l'interval menys 0,1; a Sheets en català el decimal és la coma). Cada fila correspon a un interval:

    | Interval | [4,6) | [6,8) | [8,10) | ... | [24,26) |
    |---|---|---|---|---|---|
    | Marca de classe (A) | 5 | 7 | 9 | ... | 25 |
    | Límit superior restat (B) | 5,9 | 7,9 | 9,9 | ... | 25,9 |

2. A la cel·la C2 (dècada de 1950) escriu:

    ```
    =FREQÜÈNCIA(estiu_1950!A:A; B2:B12)
    ```

    i a la cel·la D2 (dècada de 2010):

    ```
    =FREQÜÈNCIA(estiu_2010!A:A; B2:B12)
    ```

*(Substitueix `estiu_1950` i `estiu_2010` pel nom de les teves pestanyes amb la TN de cada dècada. Si el teu Sheets està en anglès, la funció és `FREQUENCY`.)*

**Explicació:** `FREQÜÈNCIA(dades; límits)` retorna, per a cada límit, quants valors són més petits o iguals que aquest límit i més grans que l'anterior. Dona 11 freqüències (una per interval), més una 12a per als valors per damunt de l'últim límit, que ha de ser 0.

Resultat esperat:

| Interval | [4,6) | [6,8) | [8,10) | [10,12) | [12,14) | [14,16) | [16,18) | [18,20) | [20,22) | [22,24) | [24,26) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $n_i$ (1950s) | 0 | 0 | 15 | 58 | 156 | 296 | 351 | 245 | 95 | 4 | 0 |
| $n_i$ (2010s) | 0 | 0 | 9 | 40 | 110 | 214 | 302 | 324 | 180 | 38 | 3 |

(Cadascuna suma 1.220 nits.)

**Interpretació:** les nits tropicals són les dels intervals a partir de `[20,22)`. La part de la dreta del límit de 20 ºC creix: de 99 nits (8,11%) a la dècada de 1950 a 221 (18,11%) a la dècada de 2010.

### Pas 3 — Polígon de freqüències

El polígon uneix amb línies les **marques de classe** (centres dels intervals) amb la seva freqüència. És molt útil per **superposar** dues distribucions en un sol gràfic.

Selecciona les marques de classe (columna A) i les dues columnes de freqüències (C i D, 1950s i 2010s) → **Inserir → Gràfic → Gràfic de línies** (o **de dispersió amb línies**). Obtindràs les dues corbes superposades. Si cal, fixa els mateixos eixos que als histogrames i afegeix-hi una llegenda amb els noms de les dues dècades.

**Interpretació:** la corba de la dècada de 2010 té la mateixa forma que la de la dècada de 1950, però **desplaçada cap a la dreta**.

### Pas 4 — Gràfics de línies: l'evolució any a any

Fins ara hem comparat dues dècades. Per veure **tots** els anys, cal una sèrie temporal. Calculem dues coses per any: les nits tropicals i la `TN` mitjana d'estiu.

1. Nits tropicals per any: a una pestanya nova, escriu els anys 1950–2025 a la columna A (de la fila 2 a la 77) i, a la B:
   ```
   =COMPTA.SI.CONJ(estiu!A:A; A2; estiu!F:F; ">=20")
   ```
2. TN mitjana per any, a la C:
   ```
   =MITJANA.SI(estiu!A:A; A2; estiu!F:F)
   ```
3. Selecciona A i B → **Inserir → Gràfic → Gràfic de línies**. Fes-ne un altre amb A i C.
4. Per a la línia de la mitjana, afegeix una columna D amb `=MITJANA($B$2:$B$77)` repetida a totes les files, i inclou-la com a segona sèrie del gràfic de les nits tropicals.

**Explicació:**

- `COMPTA.SI.CONJ(estiu!A:A; A2; estiu!F:F; ">=20")` compta les files de la pestanya `estiu` on l'any és el de la columna A i `TN ≥ 20`: les nits tropicals de cada estiu. Obtenim 76 files, una per any. Si el teu Sheets està en anglès, la funció és `COUNTIFS`.
- `MITJANA.SI(estiu!A:A; A2; estiu!F:F)` calcula la mitjana de `TN` de les files d'aquell any: la `TN` mitjana de cada estiu.
- La columna D, amb `$B$2:$B$77` fixat, dona sempre el mateix valor (13,5 nits per estiu) i el gràfic la dibuixa com una línia horitzontal de referència.

**Interpretació:** els dos gràfics expliquen la mateixa història: un mínim a la dècada de 1970 (anys amb 0 nits tropicals!), un lleuger augment als 1980–90, i una **pujada clara des del 2000**, amb el rècord a 2025 (47 nits). L'alternança d'anys amb valors alts i baixos també ens avisa d'una cosa important: **hi ha molta variabilitat entre anys**. Aquesta variabilitat és el tema de l'Activitat 9.

## Per practicar

a) Fes l'histograma de la dècada de **2020** (2020–2025, 732 nits). Quin és l'interval modal? *(Resposta esperada: [18,20).)* Per comparar-lo amb els altres, quin tipus de freqüència hauries d'usar (absoluta o relativa) i per què? Recorda que té menys nits.

b) Fes l'histograma de la dècada de 1950 deixant la mida del segment en automàtic i compara'l amb el que has fet amb mida del segment 2. Quin avantatge té escollir nosaltres els límits?

c) Fes un gràfic de línies de les nits tropicals **només per al juliol** de cada any. És més o menys "serrat" que el de tot l'estiu? *(Pista: afegeix a `COMPTA.SI.CONJ` un criteri més sobre la columna del mes, `estiu!B:B; 7`.)*

d) Posa en un sol gràfic de línies la TN mitjana d'estiu **i** la de l'hivern (mesos 12, 1, 2). Evoluciona igual? *(Pista: crea una pestanya `hivern` amb `FILTRA`, com has fet amb `estiu`, però amb la condició dels mesos 12, 1 i 2.)*

## Resum de l'activitat

- Hem construït **histogrames** (gràfic d'histograma), **polígons de freqüències** i **gràfics de línies**.
- Hem après a comparar distribucions amb **la mateixa escala vertical**.
- A Sheets: `FILTRA` per dècada, `FREQÜÈNCIA` per a la taula d'intervals, `COMPTA.SI.CONJ` i `MITJANA.SI` per any.
- Hem vist que la distribució de `TN` d'estiu s'ha desplaçat prop d'1 ºC cap amunt (de la dècada de 1950 a la de 2010) i que les nits tropicals han passat de ser el 8% a ser el 18% a la dècada de 2010.
- A Sheets, l'histograma i les línies són natius; la taula exacta d'intervals cal fer-la amb `FREQÜÈNCIA`.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 7 amb R](../r/07_grafics_histogrames_linies.md).

**Següent pas (Activitat 8):** resumirem una distribució amb **un sol número**: les mesures de **centralitat** (mitjana, mediana i moda).
