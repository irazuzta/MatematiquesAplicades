# Activitat 11 — Síntesi: ha canviat el clima d'estiu a Nulles?

*Laboratori · Google Sheets · Tancament dels Blocs 1–5*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat11_Sintesi_Informe_Sheets.pdf){ .md-button }

## Context

Al llarg del curs hem treballat sempre amb les mateixes dades: el registre diari de temperatures de l'estació de Nulles/Valls (Servei Meteorològic de Catalunya, 1950–2025). Hem après a **resumir-les en taules** (Bloc 1), a **representar-les** (Bloc 2), a calcular-ne el **centre** (Bloc 3), la **dispersió** (Bloc 4) i la **posició** (Bloc 5).

Ara és el moment d'ajuntar-ho tot per respondre una pregunta:

> **Ha canviat el clima d'estiu a Nulles des de 1950?**

No es tracta de fer càlculs nous, sinó d'**escollir les evidències** que has après a obtenir, **presentar-les** i **interpretar-les** en un petit informe. Aquesta activitat és el **treball de tancament** del bloc d'estadística descriptiva.

## Què has de lliurar

Un **informe d'una pàgina** (un document de text amb els gràfics enganxats) amb aquesta estructura:

1. **Pregunta i dades** (2–3 frases): quina és la pregunta, d'on surten les dades, quin període cobreixen i què entenem per "estiu" (juny–setembre).
2. **Evidència 1 — Nits tropicals per dècada**: una taula i un gràfic de barres.
3. **Evidència 2 — El centre**: la mitjana i la mediana de la temperatura mínima per dècada.
4. **Evidència 3 — La dispersió**: la desviació típica de la temperatura mínima per dècada.
5. **Evidència 4 — La posició**: un boxplot per dècada, amb el llindar dels 20 ºC.
6. **Conclusió i limitacions**: la resposta a la pregunta, justificada amb dades, i què no podem afirmar.

Cada evidència porta **una taula o un gràfic** i, a sota, **una o dues frases d'interpretació** amb xifres concretes.

## Preparació

Reutilitza el que ja tens fet:

- La pestanya `estiu_tn` de l'Activitat 10: dues columnes, la **dècada** (`A`) i la **`TN`** (`B`) de les 9.272 nits d'estiu (files 2–9273).
- El script del boxplot de l'[annex](annex_boxplot_script.md).

## Evidència 1 — Nits tropicals per dècada

Per a cada dècada, comptem les nits tropicals ($TN \ge 20$ ºC) i el total de nits:

```
=COMPTA.SI.CONJ(estiu_tn!A2:A9273; 1950; estiu_tn!B2:B9273; ">=20")
=COMPTA.SI(estiu_tn!A2:A9273; 1950)
```

El percentatge és el primer valor dividit pel segon. Fes un **gràfic de columnes** amb el percentatge de cada dècada.

!!! warning "Error habitual: comparar nombres absoluts de dècades de mida diferent"

    La dècada de 2020 només té **6 anys** (2020–2025), és a dir, 732 nits en lloc de 1.220. Per comparar dècades, fes servir el **percentatge**, no el nombre de nits.

**Has d'obtenir:**

| Dècada | Nits tropicals | Nits d'estiu | % de nits tropicals |
|---|---|---|---|
| 1950 | 99 | 1.220 | 8,11% |
| 1960 | 76 | 1.220 | 6,23% |
| 1970 | 32 | 1.220 | 2,62% |
| 1980 | 78 | 1.220 | 6,39% |
| 1990 | 131 | 1.220 | 10,74% |
| 2000 | 184 | 1.220 | 15,08% |
| 2010 | 221 | 1.220 | 18,11% |
| 2020 | 206 | 732 | 28,14% |

![Percentatge de nits tropicals per dècada (aspecte orientatiu)](../../assets/laboratori/imatges/fig11_barres.png)

*Aspecte orientatiu del gràfic.*

**Pista d'interpretació:** compara el percentatge de la dècada de 1950 amb el de la de 2020. Quantes vegades més freqüent és una nit tropical? Quina és la dècada amb menys nits tropicals?

## Evidència 2 — El centre

Per a cada dècada, calcula la mitjana i la mediana de la `TN`:

```
=MITJANA(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950))
=MEDIANA(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950))
```

**Has d'obtenir** (en ºC):

| Dècada | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 | 2010 | 2020 |
|---|---|---|---|---|---|---|---|---|
| Mitjana | 16,35 | 15,97 | 15,41 | 16,32 | 16,43 | 17,09 | 17,27 | 18,11 |
| Mediana | 16,5 | 16,1 | 15,6 | 16,5 | 16,7 | 17,4 | 17,5 | 18,5 |

!!! note "Una petita diferència a la mediana"

    La funció `MEDIANA` de Sheets pot donar **17,6** a la dècada de 2010 en comptes de 17,5, perquè interpola entre els dos valors centrals. Els valors de la taula són els de la definició del curs; una dècima de diferència no canvia la conclusió.

**Pista d'interpretació:** la mitjana i la mediana, quant han pujat entre la dècada més freda (1970) i la de 2020? Van parelles?

## Evidència 3 — La dispersió

Calcula la desviació típica de la `TN` per dècada (la del curs, amb divisor $n$):

```
=DESVEST.P(FILTRA(estiu_tn!B2:B9273; estiu_tn!A2:A9273=1950))
```

**Has d'obtenir** (en ºC):

| Dècada | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 | 2010 | 2020 |
|---|---|---|---|---|---|---|---|---|
| Desviació típica | 2,65 | 2,73 | 2,56 | 2,70 | 2,87 | 2,75 | 2,82 | 2,72 |

**Pista d'interpretació:** la desviació típica ha canviat gaire? Si la mitjana puja però la dispersió es manté, què vol dir això sobre la forma de la distribució: es desplaça, s'eixampla, o les dues coses?

## Evidència 4 — La posició: boxplot per dècada

Selecciona les dues columnes de `estiu_tn` (`A1:B9273`) i executa **Boxplot → Crea el boxplot de la selecció**. Amb la taula `boxplot_calculs` i el gràfic, **afegeix al gràfic o a l'informe** la comparació amb el llindar de 20 ºC.

![Boxplot de la TN d'estiu per dècada (aspecte orientatiu)](../../assets/laboratori/imatges/fig10_sheets_boxplot.png)

*Aspecte orientatiu del boxplot. La línia dels 20 ºC l'has d'afegir tu.*

Complementa'l amb dos números de la taula de càlculs:

- el **Q3 de la dècada de 2020**: val **20,0 ºC**, és a dir, una quarta part de les nits d'estiu són tropicals;
- el **Q3 de la dècada de 1950**: val **18,3 ºC**.

**Pista d'interpretació:** descriu què passa amb la caixa dècada a dècada (es mou? canvia d'amplada?). On és la mediana dins la caixa a la dècada de 2020? Hi ha valors atípics? Són alts o baixos?

## Conclusió i limitacions

La conclusió ha de **respondre la pregunta** amb una afirmació clara, i **justificar-la amb dades** de les quatre evidències. Una estructura possible:

1. **Afirmació**: "Sí/No, el clima d'estiu a Nulles ha canviat, i..." (en quin sentit).
2. **Dades que ho sostenen**: dues o tres xifres de les evidències (per exemple, el percentatge de nits tropicals en dues dècades, la mitjana, el Q3).
3. **Matís**: què no canvia (per exemple, la dispersió).
4. **Limitacions**: què no podem afirmar.

Aquestes són limitacions que pots (i has de) esmentar:

- Les dades són d'**una sola estació**, situada a l'**interior** (a uns 230 m d'altitud): no representen tot Catalunya.
- Només hem mirat els **mesos de juny a setembre** i la **temperatura mínima**.
- La dècada de **2020 només té sis anys**: els seus resultats són menys fiables que els de les dècades completes.
- Hem **descrit** un canvi, però **no n'hem explicat les causes**: una taula o un gràfic no demostren per si sols el motiu d'una evolució.

## Rúbrica orientativa

| Criteri | Excel·lent (4) | Notable (3) | Suficient (2) | Insuficient (1) |
|---|---|---|---|---|
| **Dades i càlculs** | Les quatre evidències són completes i els valors coincideixen amb els esperats. | Hi ha petits errors o alguna evidència incompleta. | Falten dues evidències o hi ha errors importants. | Pocs càlculs o no verificables. |
| **Gràfics i taules** | Clars, amb títol, eixos i unitats, i adequats al tipus de dada. | Correctes però amb algun element que falta. | Poc llegibles o amb el tipus de gràfic poc adequat. | Absents o incorrectes. |
| **Interpretació** | Cada evidència té una interpretació amb xifres concretes. | Interpretació correcta però amb poques xifres. | Descriu el gràfic sense interpretar-lo. | No hi ha interpretació. |
| **Conclusió i limitacions** | Respon la pregunta, la justifica amb dades i esmenta almenys dues limitacions. | Respon i justifica, amb una limitació. | Respon sense justificar prou. | No respon la pregunta. |

## Resum de l'activitat

- Hem **ajuntat** les eines dels cinc blocs (taules, gràfics, centre, dispersió i posició) per respondre una pregunta amb dades reals.
- Hem vist que el canvi a Nulles és un **desplaçament**: la mitjana puja uns 2,7 ºC des de la dècada de 1970, però la desviació típica es manté a prop dels 2,7 ºC, i per això el percentatge de nits tropicals passa del 8,11% (anys 50) al 28,14% (anys 20).
- Hem après a **comunicar** els resultats: una evidència, una taula o un gràfic, i una interpretació amb xifres.
- Hem identificat les **limitacions** d'una anàlisi: una sola estació, uns mesos concrets i una dècada incompleta.

**Tancament del recorregut (Blocs 1–5):** hem passat de les dades brutes a taules, gràfics, resums de centre, dispersió i posició, sempre sobre el mateix conjunt de dades. El següent bloc del curs és la **relació entre dues variables** (correlació i regressió), on ens preguntarem, per exemple, *quant augmenten les nits tropicals cada any?* Ho veuràs a l'[Activitat 12](12_recta_regressio_nits_tropicals.md).
