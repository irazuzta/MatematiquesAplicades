# Activitat 6 — Gràfics I: sectors, barres i Pareto

*Laboratori · Google Sheets · Relacionat amb [Bloc 2 — Representacions gràfiques](../../teoria/02_representacions_grafiques.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat6_Grafics_I_Sectors_Barres_Pareto_Sheets.pdf){ .md-button }

## Context

Fins ara hem sabut **comptar** nits tropicals i organitzar-les en taules. Però una taula de números es llegeix lentament; un bon gràfic, en canvi, es llegeix ràpidament. En aquesta activitat farem servir tres gràfics del Bloc 2 per respondre dues preguntes sobre les nits tropicals de Nulles (1950–2025):

1. **En quins mesos es concentren?** (sectors i Pareto)
2. **Ha canviat aquest repartiment entre el passat i el present?** (barres agrupades)

La variable que ara estudiem és el **mes** en què es dóna cada nit tropical: una variable qualitativa ordinal (juny, juliol, agost, setembre). Recorda del Bloc 2: per a una variable així els gràfics adequats són el diagrama de **sectors**, el de **barres** i el **diagrama de Pareto** (barres ordenades de més a menys, amb una línia de percentatge acumulat).

## Objectius

- Construir un diagrama de **sectors** amb Google Sheets i saber quan és (i quan no és) una bona elecció.
- Construir un diagrama de **barres** (gràfic de columnes) i un de **barres agrupades** per comparar dos períodes.
- Construir un diagrama de **Pareto** amb un gràfic combinat i interpretar la "regla del 80%".
- Descobrir què fa Sheets fàcilment (sectors i columnes) i què requereix una mica més de feina manual (el Pareto).

## Treballem amb Google Sheets

Fem tot el recorregut amb el full de càlcul, partint de les dades que ja vas importar a l'Activitat 0 (a la pestanya `Dades`: columnes A = ANY, B = MES, ..., F = TN).

### Pas 0 — Preparació

Aquesta activitat és independent: si no tens la pestanya amb les nits d'estiu, cal crear-la. Crea una pestanya nova (`estiu`) amb les nits d'estiu, tal com a l'Activitat 2:

```
=FILTRA(Dades!A2:F27760; (Dades!B2:B27760>=6) * (Dades!B2:B27760<=9))
```

**Explicació:** `FILTRA` es queda només amb les files que compleixen la condició. El producte `*` combina les dues condicions: es queden les files amb "mes ≥ 6 **i** mes ≤ 9", és a dir, els mesos de juny, juliol, agost i setembre. La nova pestanya `estiu` conserva les mateixes columnes que `Dades` (A = ANY, B = MES, ..., F = TN).

!!! note "Nota"

    Si el teu Sheets està en anglès, les funcions es diuen `FILTER`, `COUNTIFS`, etc. Les que fem servir als apartats següents tenen sempre un nom en anglès equivalent.

### Pas 1 — La taula per mes

Recorda que una nit és **tropical** si la temperatura mínima compleix TN ≥ 20.

Escriu els noms dels mesos a la columna H (H2: `juny`, ... H5: `setembre`) i els números 6–9 a la I. A la J, compta les nits tropicals amb `COMPTA.SI.CONJ`:

```
=COMPTA.SI.CONJ(estiu!B:B; I2; estiu!F:F; ">=20")
```

**Explicació:** `COMPTA.SI.CONJ(rang1; criteri1; rang2; criteri2)` compta les files on es compleixen **totes** les condicions alhora: aquí, "mes = I2" **i** "TN ≥ 20". Fixa't que el criteri numèric amb comparador va **entre cometes**: `">=20"`. Arrossega la fórmula fins a la fila 5.

A la K, el percentatge: `=J2/SUMA($J$2:$J$5)` (format %, amb un decimal). Arrossega'l també fins a la fila 5.

**Explicació:** dividim cada recompte pel total de la columna J. Els `$` fixen el rang `$J$2:$J$5` perquè no es desplaci quan arrossegues la fórmula cap avall. Les columnes J i K són, respectivament, $n_i$ i $f_i$ (Activitat 1).

Has d'obtenir:

| Mes | $n_i$ | $f_i$ (%) |
|---|---|---|
| juny | 42 | 4,1% |
| juliol | 355 | 34,6% |
| agost | 533 | 51,9% |
| setembre | 97 | 9,4% |
| **Total** | **1.027** | **100%** |

La suma de la columna J ha de ser 1.027 (les nits tropicals d'estiu). *(A l'octubre hi ha 4 nits tropicals més, però en el nostre projecte l'estiu és de juny a setembre, i les deixem fora.)*

### Pas 2 — Gràfic de sectors

Selecciona les columnes de nom (H) i recompte (J) → **Inserir → Gràfic** → tipus **Gràfic circular**. A **Personalitza → Gràfic circular** pots mostrar el percentatge a cada sector i canviar-ne els colors.

*(Les columnes H i J no són contigües: selecciona primer H2:H5 i, mantenint premuda la tecla Ctrl —o Cmd al Mac—, selecciona J2:J5.)*

**Què hi veiem:** un cercle dividit en quatre sectors. El de l'agost (51,9%) ocupa més de la meitat del cercle; el del juliol (34,6%) ocupa aproximadament un terç; el del setembre (9,4%) i el del juny (4,1%) són sectors petits. L'angle de cada sector és proporcional a la freqüència (recorda del Bloc 2: angle = $f_i$ · 360º).

!!! tip "Quan és bona idea un diagrama de sectors?"

    Quan hi ha **pocs sectors** (3–5) i volem veure "quina part del total" és cada categoria. Aquí funciona bé: agost i juliol són, de seguida, més de la meitat i un terç del cercle. Amb 12 mesos seria molt difícil de llegir i de comparar: l'ull és dolent comparant angles.

### Pas 3 — Gràfic de columnes

Amb les mateixes dades (noms de la H i recompte de la J), tria ara el tipus **Gràfic de columnes**.

**Què hi veiem:** quatre columnes, una per mes, amb l'alçada igual al nombre de nits tropicals: l'agost és la més alta (533) i el juny la més baixa (42). Les columnes permeten comparar alçades amb molta més precisió que els angles d'un sector. Ara anem un pas més enllà: **comparar dos períodes**.

### Pas 4 — Columnes agrupades: abans i ara

Comparem els anys **1950–1989** (40 anys) amb **2000–2025** (26 anys). Com els períodes no tenen la mateixa durada, no podem comparar nits absolutes: dividirem pel nombre d'anys per obtenir **nits tropicals per any**.

Construeix una taula de tres columnes (R, S i T), amb aquesta disposició (fila 1 = encapçalaments; files 2–5 = els quatre mesos, alineats amb les files de la taula del Pas 1):

- R1: `Mes`, S1: `1950-1989`, T1: `2000-2025`.
- R2:R5: els noms dels mesos (per exemple, `=H2`, arrossegat fins a la fila 5).
- S2 (nits per any, 1950–1989) i T2 (nits per any, 2000–2025):

```
=COMPTA.SI.CONJ(estiu!B:B; I2; estiu!F:F; ">=20"; estiu!A:A; "<=1989") / 40
=COMPTA.SI.CONJ(estiu!B:B; I2; estiu!F:F; ">=20"; estiu!A:A; ">=2000") / 26
```

Arrossega les dues fórmules fins a la fila 5 i mostra els valors amb dos decimals.

**Explicació:**

- Afegim una tercera parella rang-criteri a `COMPTA.SI.CONJ`: l'any (columna A de `estiu`) ha de ser "≤ 1989" (primer període) o "≥ 2000" (segon període). Així es compten les nits tropicals del mes `I2` dins de cada període.
- Dividim per 40 i per 26, que són els anys de cada període: passem de "nits totals" a "nits **per any**".

Selecciona la taula (R1:T5: mesos + 2 columnes) i insereix un gràfic de columnes: Sheets agrupa automàticament les columnes per sèrie, de manera que cada mes mostra una columna per al període 1950–1989 i una altra per al període 2000–2025. Els encapçalaments de la fila 1 s'utilitzen com a noms de la llegenda.

**Interpretació:** abans, una mitjana de 2,4 nits al juliol i 4,1 a l'agost per any; ara, 8,6 al juliol i 11,1 a l'agost. I el més espectacular: el **juny** passa de 0,03 nits per any a 1,6. La temporada tropical s'ha **intensificat** i també **s'ha allargat** cap als extrems (juny i setembre).

### Pas 5 — Diagrama de Pareto

El diagrama de Pareto ordena les categories de **més a menys freqüent** i hi superposa la línia del **percentatge acumulat**. S'utilitza per respondre: *quines poques categories expliquen la major part del fenomen?* (la "regla del 80/20").

Sheets **no té un gràfic "Pareto" propi**, però el podem construir amb un **gràfic combinat**:

1. Escriu a la cel·la M2 la fórmula `=ORDENA(H2:J5; 3; FALS)`: ordena la taula (nom, mes, recompte) per la 3a columna, de més a menys, i omple M2:O5 (noms a la M, recompte a la O).
2. A la columna P, calcula l'acumulat: `P2`: `=O2/SUMA($O$2:$O$5)` i `P3`: `=P2+O3/SUMA($O$2:$O$5)` (arrossega fins a P5). L'últim valor ha de ser 1 (100%).
3. Selecciona els noms (M), el recompte (O) i l'acumulat (P) → **Inserir → Gràfic → Gràfic combinat**.
4. A **Personalitza → Sèrie**, assigna la sèrie de l'acumulat a l'**eix dret** i canvia'n el tipus a **Línia**.

**Explicació:** la columna P és la freqüència relativa acumulada $F_i$ (com a l'Activitat 3): a cada mes li suma el percentatge dels mesos anteriors, ja ordenats de més a menys freqüent. Per això l'últim valor és sempre el 100%. Les barres (recomptes) es llegeixen a l'eix esquerre i la línia (percentatge acumulat) a l'eix dret.

El resultat és equivalent al diagrama de Pareto clàssic, amb una mica més de feina manual. Les barres van ordenades: agost, juliol, setembre i juny. La línia puja del 51,9% (agost) al 86,5% (agost + juliol), al 95,9% (+ setembre) i al 100% (+ juny).

**Interpretació:** agost = 51,9%; agost + juliol = 86,5%; + setembre = 95,9%. Per saber quants mesos calen per superar el 80%, busca a la columna P el primer valor més gran que 0,8. **Dos mesos de quatre (agost i juliol) ja superen el 80% del total**: les nits tropicals estan molt concentrades a l'agost i el juliol.

## Per practicar

a) **Pareto de contrast.** Fes un Pareto dels **dies de pluja** (`PPT ≥ 1` mm) per mes, amb els 12 mesos. Veuràs que cal **9 de 12 mesos** per superar el 80%: la pluja no es concentra (el mes més plujós, el maig, només aporta l'11%). Per què és tan diferent de les nits tropicals? *Pista: escriu els números 1–12 en una columna i, amb tota la pestanya `Dades` (no només l'estiu), compta els dies de pluja de cada mes amb `=COMPTA.SI.CONJ(Dades!B:B; H2; Dades!D:D; ">=1")`, on H2 conté el número del mes. Després ordena i calcula l'acumulat com al Pas 5.*

b) Fes un diagrama de sectors dels 12 mesos del punt (a). És fàcil de llegir? Compara'l amb el de columnes.

c) Repeteix el gràfic de columnes agrupades amb **dècades** (1950s, 2010s...) en lloc dels dos períodes. *Pista: canvia el criteri de l'any de `COMPTA.SI.CONJ` (per exemple, any ≥ 1950 i any ≤ 1959) i divideix pels anys de la dècada; recorda que la dècada de 2020 només té 6 anys.*

d) Explica, amb les teves paraules, per què comparem "nits per any" i no "nits totals" en el gràfic d'abans i ara.

## Resum de l'activitat

- Hem representat la distribució mensual de les nits tropicals amb **sectors**, **columnes** i **columnes agrupades**, i hem après quan convé cada gràfic.
- A Sheets, sectors i columnes són gràfics natius; el Pareto es fa amb un gràfic combinat.
- Hem construït un **Pareto**: dos mesos (agost i juliol) concentren el 86,5% de les nits tropicals.
- Hem vist que la temporada tropical s'ha intensificat i allargat (juny i setembre).
- Funcions de Sheets utilitzades: `FILTRA`, `COMPTA.SI.CONJ`, `SUMA`, `ORDENA`.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 6 amb R](../r/06_grafics_sectors_barres_pareto.md).

**Següent pas (Activitat 7):** passarem de variables qualitatives a la **variable contínua** `TN`: histogrames, polígons de freqüències i gràfics de línies per veure com ha evolucionat al llarg dels anys.
