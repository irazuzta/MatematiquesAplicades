# Activitat 10 — Percentils, quartils i diagrama de caixa

*Laboratori · Google Sheets · Relacionat amb [Bloc 5 — Percentils, quartils i boxplot](../../teoria/05_percentils_boxplot.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat10_Percentils_Quartils_Boxplot_Sheets.pdf){ .md-button }

## Context

La mitjana i la desviació típica (Activitats 8 i 9) són molt útils, però tenen un punt feble: **es deixen influir pels valors extrems**. Els **percentils** ofereixen una altra manera, més robusta, de descriure una distribució: el **percentil p** és el valor que deixa per sota el *p*% de les dades. Els tres més importants són els **quartils**: Q1 (percentil 25), Q2 = mediana (percentil 50) i Q3 (percentil 75). La distància Q3 − Q1 és el **rang interquartílic** (IQR) i mesura la dispersió del 50% central de les dades.

Amb aquests cinc números (mínim, Q1, mediana, Q3, màxim) es construeix el **diagrama de caixa** (*boxplot*), el gràfic estrella per **comparar grups**. És exactament el que volem fer: comparar les **vuit dècades** de la temperatura mínima d'estiu a Nulles, i veure de manera visual què ha passat amb **el llindar dels 20 ºC** que defineix la nit tropical.

Aquesta activitat ens permetrà respondre preguntes concretes:

- *Quin percentil és els 20 ºC a la dècada de 1950? I a la de 2020?*
- *Com han canviat Q1, la mediana i Q3 de dècada en dècada?*
- *Quins valors són "atípics" (outliers)?*

!!! note "Google Sheets no té diagrama de caixa"

    Sheets no ofereix el boxplot com a tipus de gràfic. En aquesta activitat el construirem igualment, amb un gràfic de **columnes apilades**, i veurem com es pot fer **automàticament** amb un petit script. Així entendrem què representa cada part de la caixa.

## Objectius

- Calcular **percentils i quartils** amb `QUARTIL` i `PERCENTIL`, i conèixer la diferència entre el mètode de Sheets i el del curs.
- Interpretar un valor com a **posició** dins de la distribució (en quin percentil és el llindar de 20 ºC).
- Calcular els **límits** $Q_1 - 1{,}5 \cdot IQR$ i $Q_3 + 1{,}5 \cdot IQR$, els **bigotis** i els **valors atípics**.
- Construir i llegir un **boxplot** a Sheets, i comparar **dècades** amb boxplots paral·lels.
- Valorar la **simetria** d'una distribució a partir de la posició de la mediana dins la caixa.

## Treballem amb Google Sheets

### Pas 0 — Preparació

Necessitem una taula amb dues columnes: la **dècada** i la **temperatura mínima (`TN`)** de cada nit d'estiu. Si no ho has fet a l'Activitat 9, afegeix primer una columna `DECADA` a la pestanya `Dades` (columna `G`):

```
G1:  DECADA
G2:  =ENT(A2/10)*10
```

i arrossega la fórmula fins a l'última fila. Després crea una pestanya nova, `estiu_tn`, i escriu:

```
A1:  dècada
B1:  TN
A2:  =FILTRA(Dades!G2:G27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9))
B2:  =FILTRA(Dades!F2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9))
```

**Explicació:** les dues fórmules apliquen **el mateix filtre** (mesos de juny a setembre) a dues columnes diferents. Com que filtren les mateixes files, queden alineades: cada fila de `estiu_tn` té la dècada i la `TN` d'una mateixa nit. Ha de sortir una taula de **9.272** files (de la 2 a la 9273).

### Pas 1 — Quartils i percentils d'una dècada

Per a la dècada de 1950:

```
=QUARTIL(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950); 1)
=QUARTIL(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950); 2)
=QUARTIL(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950); 3)
=PERCENTIL(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950); 0,9)
```

**Explicació:**

- `QUARTIL(dades; n)`: `n` = 0 (mínim), 1 (Q1), 2 (mediana), 3 (Q3) o 4 (màxim).
- `PERCENTIL(dades; p)`: `p` entre 0 i 1 (`0,9` en català és el percentil 90).
- `FILTRA(...; estiu_tn!A2:A9273=1950)`: deixa només les 1.220 temperatures de la dècada de 1950.
- Resultat: **Q1 = 14,6; mediana = 16,5; Q3 = 18,3 ºC**; el percentil 90 és 19,8 ºC.

**Lectura:** el 25% de les nits d'estiu dels anys 50 va tenir una mínima de 14,6 ºC o menys; el 50% central, entre 14,6 i 18,3 ºC; i només un 10% va superar els 19,8 ºC.

L'IQR és `Q3 − Q1`: 18,3 − 14,6 = **3,7**.

!!! warning "Compte: Sheets i el curs no calculen els quartils exactament igual"

    `QUARTIL` i `PERCENTIL` de Sheets **interpolen** entre dos valors, mentre que la definició del curs és *el primer valor $x_i$ tal que $N_i / N \ge p$* (sense interpolar). Amb moltes dades (1.220 per dècada) els resultats són pràcticament iguals: per a la dècada de 1950 coincideixen exactament. Però amb poques dades poden diferir (per exemple, amb els 6 anys de 2020–2025). Per això, per fer el **boxplot** farem servir més endavant un script que calcula els quartils **com al curs**.

### Pas 2 — En quin percentil és el llindar de 20 ºC?

Els quartils responen a "quin valor deixa el 25% per sota?". Ara fem la pregunta **inversa**: "*aquest valor, quin percentatge de dades deixa per sota?*"

```
=COMPTA.SI.CONJ(estiu_tn!A2:A9273; 1950; estiu_tn!B2:B9273; "<20") / COMPTA.SI(estiu_tn!A2:A9273; 1950)
```

**Explicació:** el numerador compta les nits de la dècada de 1950 amb `TN < 20`, i el denominador, totes les nits d'aquella dècada. Dona **0,9189** (91,9%). A Sheets també existeix `RANG.PERCENTIL(dades; valor)`, que retorna el percentil d'un valor concret.

Així, a la dècada de 1950 el llindar de 20 ºC es troba al **percentil 91,9**: només el 8,1% de les nits el superaven. Repetint la fórmula per a cada dècada (canviant `1950`):

| Dècada | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 | 2010 | 2020 |
|---|---|---|---|---|---|---|---|---|
| % de nits amb TN < 20 | 91,9 | 93,8 | 97,4 | 93,6 | 89,3 | 84,9 | 81,9 | 71,9 |

**Interpretació:** el llindar de 20 ºC ha baixat del **percentil 92** al **percentil 72**. Dit d'una altra manera: de cada 100 nits d'estiu, a la dècada de 1950 en 8 es superaven 20 ºC; a la de 2020, en **28**.

### Pas 3 — Els límits, els bigotis i els atípics d'una dècada

Un boxplot no només té la caixa: té uns **bigotis** i marca els **valors atípics**. Es calculen així (Bloc 5):

$$\text{límit inferior} = Q_1 - 1{,}5\cdot IQR, \qquad \text{límit superior} = Q_3 + 1{,}5\cdot IQR$$

- Els **bigotis** arriben fins al valor **més extrem que encara queda dins dels límits** (no fins al límit mateix).
- Els valors **fora** dels límits són els **atípics**.

Per als anys 50: $IQR = 3{,}7$, així el límit inferior és $14{,}6 - 1{,}5 \cdot 3{,}7 = \mathbf{9{,}05}$ i el superior, $18{,}3 + 1{,}5 \cdot 3{,}7 = \mathbf{23{,}85}$. Posant els límits a les cel·les `H2` (inferior) i `I2` (superior):

```
Bigoti inferior:   =MIN(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950; estiu_tn!B2:B9273>=H2))
Bigoti superior:   =MAX(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950; estiu_tn!B2:B9273<=I2))
Atípics baixos:    =COMPTA.SI.CONJ(estiu_tn!A2:A9273; 1950; estiu_tn!B2:B9273; "<"&H2)
Atípics alts:      =COMPTA.SI.CONJ(estiu_tn!A2:A9273; 1950; estiu_tn!B2:B9273; ">"&I2)
```

**Explicació:** el bigoti inferior és el **valor més petit** entre els que són més grans o iguals que el límit inferior (`MIN` de `FILTRA`); el superior, el més gran entre els que no superen el límit superior. Els atípics es compten amb `COMPTA.SI.CONJ`.

Resultat per als anys 50: bigoti inferior **9,4**, bigoti superior **22,8** (el màxim de la dècada), **4 atípics baixos** i cap d'alt. Les 4 nits atípiques són totes **per sota**: les més fredes de l'estiu.

### Pas 4 — Totes les dècades d'un cop: l'script del boxplot

Fer aquests càlculs per a vuit dècades, i després muntar el gràfic, és llarg. Per això, a l'[annex del script](annex_boxplot_script.md) tens un petit programa (Google Apps Script) que:

1. llegeix una taula **grup | valor**;
2. calcula per a cada grup el mínim, Q1, la mediana, Q3, el màxim, l'IQR, els límits, els bigotis i els atípics (amb la **definició de quartils del curs**);
3. ho escriu en una pestanya `boxplot_calculs`, i
4. dibuixa el boxplot.

Per utilitzar-lo, un cop instal·lat segons l'annex, **selecciona** les dues columnes de la pestanya `estiu_tn` (`A1:B9273`, capçalera inclosa) i executa **Boxplot → Crea el boxplot de la selecció**.

Ha d'aparèixer la taula següent (és el que hauràs de comprovar):

| Dècada | Q1 | Mediana | Q3 | IQR | Límit inf. | Límit sup. | Bigoti inf. | Bigoti sup. | Atípics baixos | Atípics alts |
|---|---|---|---|---|---|---|---|---|---|---|
| 1950 | 14,6 | 16,5 | 18,3 | 3,7 | 9,05 | 23,85 | 9,4 | 22,8 | 4 | 0 |
| 1960 | 14,5 | 16,1 | 18,0 | 3,5 | 9,25 | 23,25 | 9,5 | 22,1 | 19 | 0 |
| 1970 | 13,8 | 15,6 | 17,3 | 3,5 | 8,55 | 22,55 | 8,7 | 21,3 | 7 | 0 |
| 1980 | 14,6 | 16,5 | 18,3 | 3,7 | 9,05 | 23,85 | 9,4 | 23,6 | 12 | 0 |
| 1990 | 14,5 | 16,7 | 18,5 | 4,0 | 8,50 | 24,50 | 8,9 | 23,5 | 5 | 0 |
| 2000 | 15,2 | 17,4 | 19,1 | 3,9 | 9,35 | 24,95 | 9,4 | 23,9 | 5 | 0 |
| 2010 | 15,3 | 17,5 | 19,3 | 4,0 | 9,30 | 25,30 | 9,3 | 24,3 | 5 | 0 |
| 2020 | 16,5 | 18,5 | 20,0 | 3,5 | 11,25 | 25,25 | 11,5 | 24,5 | 14 | 0 |

### Pas 5 — Com està fet el gràfic

El gràfic que dibuixa l'script és un gràfic de **columnes apilades**. Cada dècada és una columna formada per cinc trams, un a sobre de l'altre:

| Tram (de baix a dalt) | Què mesura | Color |
|---|---|---|
| Base | Del 0 fins al bigoti inferior | **invisible** |
| Bigoti inferior | Del bigoti inferior a Q1 | gris |
| Q1 → mediana | De Q1 a la mediana | blau clar |
| Mediana → Q3 | De la mediana a Q3 | blau fosc |
| Bigoti superior | De Q3 al bigoti superior | gris |

Cada tram és una **resta**. Per a la dècada de 1950: base = 9,4; bigoti inferior = 14,6 − 9,4 = 5,2; Q1 → mediana = 16,5 − 14,6 = 1,9; mediana → Q3 = 18,3 − 16,5 = 1,8; bigoti superior = 22,8 − 18,3 = 4,5. La suma dona 9,4 + 5,2 + 1,9 + 1,8 + 4,5 = **22,8**, que és el bigoti superior.

!!! tip "Què hi guanyem"

    La **mediana** es veu com la línia on canvia el blau clar pel blau fosc, la **caixa** és el conjunt dels dos blaus, i els **bigotis** són els trams grisos. Les columnes de càlcul que ha creat l'script (a la dreta de la taula, columnes `P` a `U`) són aquestes restes, escrites com a fórmules: les pots llegir i comprovar.

També el pots construir a mà, sense l'script: selecciona les columnes `P:U` de `boxplot_calculs`, **Inserir → Gràfic**, tria **Gràfic de columnes apilades**, i fes que la primera sèrie (la base) no es vegi (posa-hi la transparència del farciment al 0% o, si no et deixa, el color blanc).

![Boxplot de TN d'estiu per dècada (aspecte orientatiu)](../../assets/laboratori/imatges/fig10_sheets_boxplot.png)

*Aspecte orientatiu del resultat: la línia discontínua vermella dels 20 ºC l'has d'afegir tu a mà (o amb una sèrie addicional). Els valors atípics no es dibuixen: es llegeixen a la taula del Pas 4.*

!!! note "Altres eines"

    Si ho vols comparar amb un altre programa, **GeoGebra** (gratuït i al navegador) també dibuixa el diagrama de caixa amb l'eina «Anàlisi d'una variable». Calcula els quartils amb un mètode propi, així que els valors de Q1 i Q3 poden diferir lleugerament dels del curs.

### Pas 6 — Llegir els boxplots paral·lels

**Desplaçament.** La caixa **es desplaça cap amunt**, dècada a dècada, des dels anys 70 (la més freda). A la dècada de 2020 el **Q3 ja coincideix amb els 20 ºC**: una quarta part de les nits d'estiu són tropicals. L'amplada de la caixa (IQR) és **gairebé constant** (3,5–4,0): la distribució es desplaça sense canviar de forma, tal com vam veure amb la desviació típica a l'Activitat 9.

**Atípics.** Tots els atípics són **per sota**, mai per damunt: les nits d'estiu excepcionalment càlides no són un fenomen d'extrems, sinó de **desplaçament de tota la distribució**.

**Simetria.** En un boxplot, si la mediana queda al **centre de la caixa**, la distribució és aproximadament simètrica. Si queda més a prop de Q3 que de Q1 (la part de baix de la caixa és més llarga), els valors es **allarguen cap avall**; i al revés. Mira la distància de la mediana a cada quartil:

| Dècada | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 | 2010 | 2020 |
|---|---|---|---|---|---|---|---|---|
| Mediana − Q1 | 1,9 | 1,6 | 1,8 | 1,9 | 2,2 | 2,2 | 2,2 | 2,0 |
| Q3 − mediana | 1,8 | 1,9 | 1,7 | 1,8 | 1,8 | 1,7 | 1,8 | 1,5 |

Des de la dècada de 1990 la mediana queda més a prop de Q3 que de Q1 (entre 2,0 i 2,2 contra entre 1,5 i 1,8), i recordem que tots els atípics són baixos: la distribució té una **cua cap a les nits més fredes**.

**Percentil 90.** El percentil 90 és un bon "indicador de nit càlida": passa de 19,8 ºC (anys 50) a 21,5 ºC (anys 20) i **supera els 20 ºC** per primer cop a la dècada de 1990. Dit d'una altra forma: a la dècada del 2020, el 10% de les nits més càlides de l'estiu són totes tropicals. (Amb `PERCENTIL` de Sheets, el valor de la dècada de 2020 surt 21,45; és la diferència d'interpolar.)

### Pas 7 — Boxplot de les nits tropicals per any

Fem el mateix amb el **nombre de nits tropicals de cada estiu**. Utilitza la pestanya `anual` de l'Activitat 9 (ANY a la columna `A`, nits tropicals a la `B`, files 2–77). Afegeix-hi dues columnes:

```
C1:  dècada          D1:  nits
C2:  =ENT(A2/10)*10  D2:  =B2
```

(arrossega fins a la fila 77).

1. **Tots els estius junts.** Selecciona només `B1:B77` (una sola columna) i executa el script: dibuixa una sola caixa. Ha de sortir **Q1 = 6, mediana = 10, Q3 = 20**, IQR = 14, límit superior **41**, bigoti superior 36 i **tres atípics alts**: els estius de **2003 (42 nits), 2023 (45) i 2025 (47)**. Dos són molt recents.
2. **Per dècades.** Selecciona `C1:D77` i executa el script. Dins de cada dècada **no surt cap atípic** (els bigotis arriben fins a 42 a la dècada de 2000 i fins a 47 a la de 2020).

**"Atípic" depèn del grup amb què es compara.** Un estiu amb 42 nits és extrem respecte al conjunt 1950–2025, però dins de la dècada de 2000 o de 2020 és un cas més o menys esperable.

Els percentils també ens donen l'"estiu normal i el dolent": amb `=PERCENTIL(B2:B77; 0,1)` i `=PERCENTIL(B2:B77; 0,9)` surten **2 i 28**: el 10% dels estius va tenir 2 nits tropicals o menys; el 10% més calorós, 28 o més.

## Per practicar

a) Calcula, amb `QUARTIL`, el **Q1, la mediana i el Q3** de la `TN` d'estiu de la dècada de **2020** (resposta: 16,5 / 18,5 / 20,0). Què vol dir que Q3 = 20? Comprova-ho comptant la proporció de nits amb `TN >= 20` d'aquella dècada.

b) Quin és el **percentil 5** i el **percentil 95** de la `TN` d'estiu del conjunt 1950–2025? (*Pista: `=PERCENTIL(estiu_tn!B2:B9273; 0,05)`; resposta: 11,5 i 20,8 ºC.*) Interpreta'ls: entre quins valors es troba el 90% de les nits d'estiu?

c) Compara només **dues dècades** (1950 i 2010): copia a una pestanya nova les files de `estiu_tn` d'aquestes dues dècades, selecciona-les i executa el script. Quines diferències destaquen? (centre, amplada, bigotis...)

d) Mira la taula de simetria del Pas 6. En quines dècades la mediana està més a prop de Q1 que de Q3? Què indica sobre la forma de la distribució?

e) A la dècada de 2020, `MEDIANA` dona 32,5 nits tropicals per estiu, però el criteri del curs en dona **29** (és el que surt amb el script a la taula del Pas 7). Per què? *(Pista: n = 6 és parell. Quin dels dos mètodes fa la mitjana dels dos valors centrals?)*

## Resum de l'activitat

- Hem après a calcular **percentils** i **quartils** amb `QUARTIL` i `PERCENTIL`, i hem vist que Sheets **interpola**, de manera que pot diferir lleugerament de la definició del curs.
- Hem interpretat un valor com a **posició**: el llindar de 20 ºC ha passat del **percentil 92** (anys 50) al **percentil 72** (anys 20).
- Hem calculat els **límits** $Q_1 - 1{,}5 \cdot IQR$ i $Q_3 + 1{,}5 \cdot IQR$, els **bigotis** (darrer valor no atípic) i els **atípics**.
- Hem construït un **boxplot** a Sheets amb columnes apilades i amb un script, i hem comparat vuit dècades: la distribució de `TN` **es desplaça** cap amunt (la mediana puja de 16,5 a 18,5 ºC) **sense canviar de forma** (l'IQR és gairebé constant).
- Hem après a llegir la **simetria** d'un boxplot a partir de la posició de la mediana dins la caixa.
- Hem vist que "atípic" depèn del conjunt amb què es compara: els estius amb 42, 45 i 47 nits tropicals (2003, 2023 i 2025) són atípics respecte a tota la sèrie.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 10 amb R](../r/10_percentils_quartils_boxplot.md).

**Següent pas (Activitat 11):** amb tot el que has après als blocs 1–5, **redactaràs un petit informe** que respongui una pregunta: *ha canviat el clima d'estiu a Nulles?*
