# Activitat 5 — El primer gràfic: diagrama de barres per dècada

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat5_Primer_Grafic_Sheets.pdf){ .md-button }

## Context

Hem arribat al final del recorregut d'aquest bloc: a l'Activitat 4 vam obtenir la taula que resumeix tot el projecte —el percentatge de nits tropicals a Nulles, dècada rere dècada, de 1950 a 2025—. Ara falta l'últim pas, el que dona sentit visual a tota la feina anterior: **representar aquesta taula amb un gràfic**.

Recorda la taula del Bloc 1 sobre quin gràfic correspon a cada tipus de variable:

| Tipus de variable | Gràfic recomanat |
|---|---|
| Qualitativa nominal | Diagrama de sectors (o de barres) |
| Qualitativa ordinal | Diagrama de barres |
| Quantitativa discreta | Diagrama de barres |
| Quantitativa contínua (agrupada) | Histograma |

La **dècada** és, en aquest cas, una variable que tractem com si fos discreta i ordenada (1950, 1960, 1970...): per tant, el gràfic que li correspon és un **diagrama de barres**, amb una barra per dècada i una alçada proporcional al percentatge de nits tropicals.

## Objectius

- Construir un diagrama de barres a Google Sheets (el **gràfic de columnes**), a partir de la taula resum de l'Activitat 4.
- Aprendre a personalitzar un gràfic bàsic: títol, noms dels eixos, colors i escala.
- Distingir visualment la dècada incompleta (2020) de les altres.
- Interpretar críticament què mostra —i què no mostra— aquest primer gràfic (per exemple, per què la darrera barra "no és comparable del tot" amb les altres, tal com vam veure a l'Activitat 4).

## Treballem amb Google Sheets

Fem tot el recorregut amb el full de càlcul, partint de les dades que ja vas importar a l'Activitat 0.

### Pas 1 — Tenir les dades a punt

Necessites la taula resum que vam construir a l'Activitat 4 (la dècada, el nombre de nits d'estiu, el nombre de nits tropicals i el percentatge de nits tropicals de cada dècada). Pots haver-la obtingut amb fórmules soltes o amb la taula dinàmica; si no la tens, torna a fer l'[Activitat 4](04_agrupar_decades.md).

Per fer el gràfic només necessitem **dues columnes**: la dècada (1950, 1960, ..., 2020) i el percentatge. Les dues han d'estar ordenades de la dècada més antiga a la més recent.

### Pas 2 — El gràfic més senzill possible

1. Selecciona les dues columnes de la taula resum: la de la dècada i la del percentatge.
2. **Inserir → Gràfic**.
3. A la pestanya "Configuració", tria el tipus **"Gràfic de columnes"** (el diagrama de barres vertical).

Amb aquests tres passos Sheets ja dibuixa un diagrama de barres. Però, tal com queda, el gràfic és difícil d'interpretar: no sabem què representa cada barra ni què hi ha als eixos. Anem a millorar-lo.

### Pas 3 — Afegint títol, noms dels eixos, color i escala

A la pestanya "Personalitza" de l'editor de gràfics pots canviar els elements següents:

| Element | Què fa |
|---|---|
| Títol del gràfic (**Personalitza → Títols del gràfic i dels eixos**) | El **títol**, a la part superior. Per exemple: `Percentatge de nits tropicals per dècada (Nulles, estiu)`. |
| Títol de l'eix horitzontal (mateix apartat) | El nom de l'**eix horitzontal**. Per exemple: `Dècada`. |
| Títol de l'eix vertical (mateix apartat) | El nom de l'**eix vertical**. Per exemple: `% de nits tropicals`. |
| Color de les barres (**Personalitza → Sèrie**) | El **color** de les barres. |
| Mínim i màxim de l'eix vertical (**Personalitza → Eix vertical**) | Els **límits de l'eix vertical**: hi posem mínim 0 i màxim 30, perquè totes les dècades es puguin comparar amb la mateixa escala (per defecte, Sheets ajusta l'escala automàticament al valor màxim, cosa que de vegades fa que els gràfics de dos anàlisis diferents no es puguin comparar visualment). |

**Explicació:** els valors del gràfic (l'alçada de cada barra) són els percentatges de la taula; les etiquetes sota cada barra són les dècades (l'any d'inici de cada dècada: 1950, 1960...). Si la dècada apareix dibuixada com una barra més en lloc de ser una etiqueta, comprova al panell "Configuració" que la columna de la dècada és l'eix X (les etiquetes) i que només el percentatge és una sèrie.

### Pas 4 — Una millora opcional: marcar la dècada incompleta

Com vam veure a l'Activitat 4, la dècada de 2020 només té 6 anys (encara no ha acabat), mentre que la resta en tenen 10. Per no confondre qui miri el gràfic, és una bona pràctica distingir visualment aquesta última barra:

1. Fes clic sobre la barra de la dècada de 2020 (la darrera).
2. A **Personalitza → Sèrie**, tria **Afegeix** per donar format a aquest punt de dades, i escull-hi un color diferent de la resta de barres (per exemple, vermell).

**Explicació:** les set primeres barres (dècades completes) conserven el color de la sèrie, i només la vuitena (dècada incompleta) té un color propi. Qui miri el gràfic veu de seguida que aquesta barra és diferent.

## El gràfic resultant: què hi observem?

El gràfic té vuit barres, una per dècada (1950, 1960, ..., 2020). Mostra visualment el mateix patró que ja havíem llegit a la taula de l'Activitat 4: una tendència **clarament ascendent** des de la dècada de 1970 (el valor més baix, 2,62%) fins a la dècada actual (28,14%, tot i ser incompleta). Un gràfic ben fet permet detectar de seguida el que a la taula de números costa més de veure: per exemple, que el creixement no és perfectament constant (hi ha una pujada i una baixada entre 1950–1970 abans que comenci la pujada sostinguda a partir de 1980–1990).

**Advertència que cal recordar sempre en llegir aquest gràfic:** la darrera barra (2020) representa només 6 anys, no 10 com la resta. Encara que hem fet servir percentatges (no valors absoluts) precisament per fer la comparació més justa, un percentatge calculat sobre menys anys és, en general, una mica menys fiable (més sensible a un any concret especialment càlid o fresc) que un calculat sobre 10 anys sencers. Aquesta idea —que mostres més petites donen resultats menys estables— la retrobarem més endavant al curs, quan parlem de com d'"anòmal" és realment aquest darrer valor.

## Per practicar

a) Modifica el gràfic de Sheets perquè, en lloc del percentatge, mostri el **nombre absolut** de nits tropicals per dècada (la columna del nombre de nits tropicals de la taula resum). Compara visualment aquest gràfic amb el de percentatges: quina diferència important hi observes per a la barra de 2020?

b) Prova de canviar el tipus de gràfic de "columnes" (barres verticals) a "barres" (horitzontals). Quin dels dos et sembla més fàcil de llegir per a aquestes dades, amb vuit categories ordenades cronològicament?

c) Escriu, amb les teves paraules, dues frases que resumeixin què li explicaries a algú que veiés per primer cop aquest gràfic, sense haver vist la taula de dades ni els passos anteriors.

## Resum de l'activitat (i tancament del bloc)

- Hem construït el nostre primer gràfic amb Google Sheets (gràfic de columnes), a partir de la taula de freqüències per dècada de l'Activitat 4.
- Hem après a personalitzar un gràfic bàsic: títol, eixos, colors, escala.
- Hem practicat una idea important d'anàlisi de dades: **avisar visualment** quan un grup de la comparació no és igual que la resta (la dècada incompleta de 2020).
- Amb aquesta activitat tanquem el recorregut complet del bloc: **dades brutes → variable pròpia (nit tropical) → filtratge → taula de freqüències (dicotòmica, per intervals, per dècada) → gràfic**. Aquest mateix recorregut —net de dades, construcció de variables, taules i gràfics— és el que tornarem a fer, amb eines noves, en cadascun dels blocs següents del curs (representacions gràfiques, mesures de centralitat, dispersió i regressió), sempre sobre aquest mateix conjunt de dades de Nulles.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 5 amb R](../r/05_primer_grafic.md).
