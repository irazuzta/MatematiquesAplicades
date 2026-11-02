# Activitat 0 — Primer contacte amb les dades i amb Google Sheets

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat0_Primer_Contacte_Sheets.pdf){ .md-button }

## Les nits tropicals. Ara i abans

Al llarg d'aquest bloc (i dels següents) treballarem sempre amb el mateix conjunt de dades reals, perquè així podrem anar aplicant cada concepte nou (taules de freqüència, gràfics, mitjana, desviació típica, regressió...) sobre un mateix "repte": **saber si les nits d'estiu són cada cop més caloroses a casa nostra**.

Les dades provenen del **Servei Meteorològic de Catalunya (Meteocat)**, de l'estació climàtica de **Nulles/Valls** (comarca de l'Alt Camp), i contenen el registre **diari** de tres variables des de l'1 de gener de 1950 fins avui:

| Variable | Nom a l'arxiu | Unitats | Significat |
|---|---|---|---|
| Precipitació acumulada diària | `PPT` | mm | Quanta pluja ha caigut aquell dia |
| Temperatura màxima diària | `TX` | ºC | La temperatura més alta que s'ha registrat aquell dia |
| Temperatura mínima diària | `TN` | ºC | La temperatura més baixa que s'ha registrat aquell dia (normalment de matinada) |

A més, cada fila té tres columnes que identifiquen **quan** s'ha pres la dada: `ANY`, `MES` i `DIA`.

**Per què ens interessa la `TN` (temperatura mínima)?** Perquè és la que fem servir per definir una **nit tropical**: una nit en què la temperatura no baixa de 20 ºC. Passar la nit per sobre de 20 ºC dificulta el descans i té efectes reals sobre la salut, per això els serveis meteorològics en porten el compte. Durant el curs construirem, pas a pas, les eines estadístiques necessàries per estudiar com ha evolucionat aquest fenomen a Nulles al llarg de més de 70 anys.

!!! note "Nota important"

    Hi ha un concepte encara més extrem, la **nit tòrrida** (TN ≥ 25 ºC). A Nulles, en tota la sèrie 1950–2025, **no s'ha donat mai** cap nit tòrrida (la TN més alta registrada a l'estiu és de 24,5 ºC). Per això, en tot el material treballarem amb el llindar de **nit tropical (20 ºC)**, que sí que és un fenomen que podem observar i mesurar en aquesta estació.

El fitxer de dades complet ([`nulles_dades_climatiques_diaries.txt`](../../assets/dades/nulles_dades_climatiques_diaries.txt), 27.759 dies) es pot descarregar per pujar-lo a Google Sheets.

## Objectius d'aquesta activitat

En aquesta primera activitat **no farem càlculs estadístics encara**: l'objectiu és només **familiaritzar-nos amb les dades i amb Google Sheets**, l'eina que farem servir tot el curs, de manera que a partir de l'Activitat 1 ja puguem centrar-nos en l'estadística.

En acabar aquesta activitat hauràs de ser capaç de:

- Importar l'arxiu de dades a Google Sheets sense errors, eliminant les files de capçalera informativa.
- Llegir les columnes del full i explicar què representa cadascuna.
- Explicar de quin **tipus de variable** es tracta cada columna (segons el que hem vist al Bloc 1: qualitativa/quantitativa, discreta/contínua).
- Comptar el nombre de files de dades amb la funció `COMPTA`.

## L'arxiu de dades

El fitxer es diu `nulles_dades_climatiques_diaries.txt`. És un arxiu de text amb una peculiaritat important: **les 11 primeres línies no són dades**, sinó una capçalera informativa sobre l'estació:

```
SERVEI METEOROLÒGIC DE CATALUNYA
Nom de la sèrie: NULLES/VALLS
Comarca: ALT CAMP
Codi sèrie: baic0022d
Variable1: PRECIPITACIÓ ACUMULADA DIÀRIA (PPT, en mm)
Variable2: TEMPERATURA MÀXIMA DIÀRIA (TX, en ºC)
Variable3: TEMPERATURA MÍNIMA DIÀRIA (TN, en ºC)
X UTM31: 354383 m
Y UTM31: 4572742 m
Z UTM31: 230 m

ANY	MES	DIA	PPT	TX	TN
1950	1	1	0	12.1	5.6
1950	1	2	0	10.6	2.1
...
```

La línia 12 (`ANY  MES  DIA  PPT  TX  TN`) és la **capçalera de la taula** (el nom de cada columna), i a partir de la línia 13 comencen les dades pròpiament dites, una fila per dia. Les columnes estan separades per **tabulacions** (la tecla de tabulador, no espais ni comes), per això diem que és un arxiu **TSV** (*tab-separated values*), format semblant al més conegut CSV (*comma-separated values*, separat per comes).

Aquest detall —que les primeres 11 línies no són dades— és el primer que haurem de tenir en compte a Google Sheets: després d'importar l'arxiu, haurem d'eliminar aquestes línies, o el full no tindrà la forma d'una taula de dades.

## Treballem amb Google Sheets

### Pas 1 — Carregar l'arxiu a Google Sheets

1. Crea un full de càlcul nou a Google Sheets.
2. Menú **Arxiu → Importa → Puja** i selecciona `nulles_dades_climatiques_diaries.txt`.
3. Google Sheets et preguntarà com vols importar-lo. Tria:
   - **Ubicació d'importació:** *Reemplaça el full actual* (o *Insereix un full nou*, com prefereixis).
   - **Tipus de separador:** normalment Sheets detecta automàticament que és una **tabulació**; si no ho fa, selecciona-ho manualment.
4. Un cop importat, veuràs que les **11 primeres files** contenen el text informatiu de la capçalera i que la fila 12 té els noms de columna (`ANY`, `MES`, `DIA`, `PPT`, `TX`, `TN`). Selecciona les files 1 a 11 (clicant als números de fila) i **elimina-les** (botó dret → *Suprimeix les files*), de manera que la fila 1 del full passi a ser `ANY MES DIA PPT TX TN` i la fila 2 sigui la primera dada (1950, 1, 1...).
5. Congela la primera fila (**Visualització → Congela → 1 fila**) perquè es vegin sempre els noms de columna encara que et desplacis avall.

Al final hauries de tenir un full net, amb capçalera a la fila 1 i dades a partir de la fila 2, amb tantes files com dies té la sèrie (27.759 dies, més de 75 anys de dades!).

### Pas 2 — Llegir les columnes del full

Un cop carregada la taula, no continuïs sense comprovar què has carregat. Desplaça't pel començament del full i fixa't en les primeres files: cada fila és un dia, i cada columna és una variable. Hauries de veure sis columnes, de la A a la F:

| Columna del full | Variable | Què conté | Valor a la primera fila de dades (1 de gener de 1950) |
|---|---|---|---|
| A | `ANY` | L'any (de 1950 a 2025) | 1950 |
| B | `MES` | El mes, de 1 a 12 | 1 |
| C | `DIA` | El dia del mes | 1 |
| D | `PPT` | Precipitació acumulada del dia (mm) | 0 |
| E | `TX` | Temperatura màxima del dia (ºC) | 12.1 |
| F | `TN` | Temperatura mínima del dia (ºC) | 5.6 |

*(Segons la configuració regional del teu full, els decimals poden aparèixer amb punt o amb coma: 12.1 o 12,1.)*

A partir d'ara, quan una fórmula faci referència a la columna `TN`, ja sabràs que és la **columna F**.

!!! warning "Comprova que els números són números"

    Per defecte, Google Sheets alinea els **números** a la dreta de la cel·la i el **text** a l'esquerra. Mira les columnes `PPT`, `TX` i `TN`: si els valors apareixen alineats a l'esquerra, Sheets els ha llegit com a text i les fórmules no funcionaran bé. En aquest cas, torna a importar l'arxiu i revisa les opcions de la finestra d'importació.

### Pas 3 — Comptar les files de dades

Per saber quantes files de dades té la taula (és a dir, la mida de la mostra: quants dies tenim registrats), fes servir la fórmula:

```
=COMPTA(A2:A)
```

**Explicació:** `COMPTA()` compta quantes cel·les d'un rang contenen un **número**. El rang `A2:A` vol dir "de la cel·la A2 fins al final de la columna A" (la columna A és `ANY`, i la fila 1 és la capçalera, que no volem comptar). El resultat hauria de ser **27.759**, un per cada dia entre l'1 de gener de 1950 i el 31 de desembre de 2025.

Pots fer la mateixa comprovació en cada columna, canviant la lletra del rang:

```
=COMPTA(F2:F)
```

Si en alguna columna el resultat és inferior a 27.759, vol dir que hi ha cel·les buides o cel·les que s'han llegit com a text; revisa-ho abans de continuar.

## Classifica les variables (repàs del Bloc 1)

Abans d'acabar, repassem els [tipus de variable (Bloc 1)](../../teoria/01_taules_frequencia.md) aplicats a aquest mateix conjunt de dades. Completa la taula:

| Variable | Tipus (qualitativa/quantitativa, nominal/ordinal/discreta/contínua) |
|---|---|
| `ANY` (any) | |
| `MES` (mes, 1–12) | |
| `DIA` (dia del mes) | |
| `PPT` (precipitació, mm) | |
| `TX` (temperatura màxima, ºC) | |
| `TN` (temperatura mínima, ºC) | |

*Pista:* pensa si cada variable resulta de **comptar** (valors aïllats, no té sentit un valor intermedi) o de **mesurar** (en teoria, qualsevol valor decimal és possible dins un interval).

## Resum de l'activitat

- Hem importat a Google Sheets el conjunt de dades (temperatures i pluviometria diàries de Nulles, 1950–2025), tenint cura d'eliminar les 11 línies de capçalera informativa.
- Hem llegit les sis columnes del full (`ANY`, `MES`, `DIA`, `PPT`, `TX`, `TN`) i hem comprovat que els valors numèrics s'han carregat com a números.
- Hem comptat les files de dades amb `COMPTA`.
- Hem repassat la classificació de variables del Bloc 1 aplicant-la a un cas real.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 0 amb R](../r/00_primer_contacte.md).

**Següent pas (Activitat 1):** definirem la nostra primera variable pròpia —si una nit és tropical o no— i construirem la nostra primera taula de freqüències amb dades reals.
