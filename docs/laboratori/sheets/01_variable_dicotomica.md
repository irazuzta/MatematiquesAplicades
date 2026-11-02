# Activitat 1 — Una variable nova: "nit tropical"? (Sí/No)

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat1_Variable_Dicotomica_Sheets.pdf){ .md-button }

## Context

Recordem d'on venim: treballem amb el registre diari de temperatures i pluviometria de l'estació de **Nulles/Valls** (1950–2025), i el nostre fil conductor és estudiar les **nits tropicals**: nits en què la temperatura mínima (`TN`) no baixa de **20 ºC**.

Fins ara, `TN` és una variable **quantitativa contínua** (pot prendre qualsevol valor decimal: 18,3 ºC, 21,7 ºC...). En aquesta activitat farem una cosa nova: **construirem una variable pròpia** a partir de `TN`, que no estava directament a l'arxiu original. Aquesta nova variable respondrà només a la pregunta *"aquesta nit, va ser tropical?"*, amb dues úniques respostes possibles: **Sí** o **No**.

Una variable amb només dues categories possibles s'anomena **variable dicotòmica** (del grec *dikho-*, "en dos"). És un cas particular de variable **qualitativa nominal** (com les que vam veure al Bloc 1: mitjà de transport, color d'ulls...), però amb només dues opcions. És, de fet, el tipus de variable més senzill possible, i per això la fem servir per introduir la taula de freqüències sobre dades reals.

## Objectius

- Entendre què és una **variable dicotòmica** i com es construeix a partir d'una condició lògica sobre una altra variable.
- Construir, a Google Sheets, una taula de freqüències ($n_i$, $f_i$) per a aquesta variable de dos valors.
- Aprendre la funció `SI` per crear la variable dicotòmica a partir d'una condició, fila per fila.
- Aprendre la funció `COMPTA.SI` per construir la taula de freqüències de manera automàtica.

Per simplificar (encara no hem filtrat per mesos d'estiu, això ho farem a l'Activitat 2), en aquesta activitat treballarem **només amb l'any 2020 sencer** com a exemple petit i manejable, abans d'escalar-ho a tota la sèrie.

## Treballem amb Google Sheets

Partirem de les dades que ja vas importar a l'Activitat 0: un full amb la capçalera a la fila 1 (`ANY`, `MES`, `DIA`, `PPT`, `TX`, `TN`, de la columna A a la F) i una fila per dia a partir de la fila 2.

### Pas 1 — Aïllar un any concret

El full conté tots els anys (1950–2025), però ara només volem l'any 2020. La manera més senzilla d'aïllar-lo és amb un **filtre**:

1. Selecciona tota la taula i aplica **Dades → Crea un filtre**.
2. A la columna `ANY`, obre el menú del filtre, desmarca "Selecciona-ho tot" i marca només **2020**.
3. Amb el filtre actiu, selecciona tota la taula visible (capçalera inclosa), copia-la (**Ctrl+C**) i enganxa-la (**Ctrl+V**) a la cel·la A1 d'un full nou, que pots anomenar `any2020`. En copiar, només es copien les files visibles, és a dir, les de 2020.

Al full `any2020` hauries de tenir la capçalera a la fila 1 i les dades de l'any 2020 de la fila 2 a la fila 367. Comprova-ho amb la fórmula de l'Activitat 0:

```
=COMPTA(A2:A)
```

Hauria de donar **366** (2020 va ser any de traspàs).

!!! note "Per què un full nou?"

    Les fórmules d'aquesta activitat fan servir intervals de files consecutives (de la fila 2 a la 367). Si treballessis amb el filtre dins del full complet, les files de 2020 no ocuparien aquestes posicions i els intervals no coincidirien. Més endavant (Activitat 2) aprendrem la funció `FILTRA`, que ens permetrà aïllar les dades amb una fórmula, sense fer clic manualment. De moment, el filtre manual és suficient.

### Pas 2 — Construir la variable dicotòmica

Ara, per a cada dia de l'any 2020, volem saber si va ser una nit tropical (`TN` ≥ 20) o no. Al full `any2020`, escriu a la cel·la `G1` el nom de la nova columna, `tropical`, i a la cel·la `G2` la fórmula (la columna `F` és `TN`):

```
=SI(F2>=20; "Sí"; "No")
```

**Explicació:**

- `SI(condició; valor_si_cert; valor_si_fals)`: la funció `SI` (en anglès `IF`) avalua la condició; si és certa, retorna el primer valor ("Sí"), i si és falsa, retorna el segon ("No").
- `F2>=20`: la condició, comparant la cel·la de temperatura mínima d'aquella fila amb 20.
- Arrossega la fórmula cap avall (o selecciona la cel·la i fes doble clic al quadradet inferior dret) fins a la fila 367, perquè s'apliqui a totes les files de l'any 2020. La condició s'avalua **per a cada fila per separat**: el resultat és una columna nova, `tropical`, amb tants "Sí"/"No" com dies té l'any (366 valors).
- Fixa't que així afegim una **columna nova** a la taula, sense modificar les columnes originals.

Mira els primers valors de la columna `G`: hauries de veure sobretot "No" als mesos d'hivern.

### Pas 3 — La taula de freqüències

Ara ja tenim, per a cada dia de l'any 2020, si va ser una nit tropical o no. Construïm la taula de freqüències d'aquesta variable dicotòmica.

**Freqüència absoluta ($n_i$) amb `COMPTA.SI`**

```
=COMPTA.SI(G2:G367;"Sí")
=COMPTA.SI(G2:G367;"No")
```

**Explicació:**

- `COMPTA.SI(rang; criteri)`: compta quantes cel·les del rang compleixen el criteri indicat. `COMPTA.SI(G2:G367;"Sí")` compta quantes cel·les de la columna `G` (la nostra variable Sí/No) contenen exactament el text `"Sí"`.
- Cada una d'aquestes fórmules dona una cel·la de la columna $n_i$ de la taula de freqüències. El total ha de ser el nombre de dies de l'any: la suma dels dos resultats hauria de donar 366.

**Freqüència relativa ($f_i$)**

Per obtenir la freqüència relativa, divideix cada resultat pel total de dies:

```
=COMPTA.SI(G2:G367;"Sí")/366
=COMPTA.SI(G2:G367;"No")/366
```

Això és exactament $f_i = n_i / N$. Si vols veure el resultat com a percentatge, aplica a la cel·la el format de percentatge (menú **Format → Número → Percentatge**).

Amb dues fórmules per categoria, doncs, obtenim la taula de freqüències completa, i només hem de canviar el criteri per fer-ho amb qualsevol altra variable de dues categories.

## La taula completa

Hauries d'arribar (per a l'any 2020, mesos d'hivern inclosos) a una taula com aquesta:

| Nit tropical? | $n_i$ | $f_i$ | $f_i$ (%) |
|---|---|---|---|
| No | 345 | 0,943 | 94,3% |
| Sí | 21 | 0,057 | 5,7% |
| **Total** | **366** | **1,00** | **100%** |

*(Comprova que els teus resultats coincideixen amb aquests valors —si no, revisa els passos anteriors abans de continuar.)*

**Interpretació:** de les 366 nits de l'any 2020, 21 van superar els 20 ºC de mínima. Fixa't, però, que aquest 5,7% barreja hivern i estiu: és evident que cap nit de gener serà tropical, així que aquest percentatge està "diluït" per mesos on el fenomen és impossible. A l'Activitat 2 solucionarem això, quedant-nos només amb els mesos d'estiu.

## Per practicar

Repeteix el procés a Google Sheets per a un altre any de la teva elecció (per exemple, 1985 o 2005) i respon. Recorda que un any que no sigui de traspàs té 365 dies, així que les dades acabaran a la fila 366 i la divisió per al càlcul de $f_i$ serà entre 365.

a) Quantes nits tropicals hi va haver aquell any?

b) Per què creus que comparar directament aquest percentatge entre dos anys diferents (any sencer, hivern inclòs) pot ser enganyós?

c) Comprova que el nombre de nits tropicals també es pot obtenir sense crear la columna `tropical`, comptant directament les temperatures mínimes de 20 o més amb `=COMPTA.SI(F2:F367;">=20")` (ajusta el final del rang a l'any que hagis triat). Ha de coincidir amb el resultat de `COMPTA.SI(G2:G367;"Sí")`.

## Resum de l'activitat

- Hem creat una **variable dicotòmica** pròpia (nit tropical: Sí/No) a partir d'una condició lògica sobre `TN`, amb la funció `SI`.
- Hem construït la taula de freqüències ($n_i$, $f_i$) amb `COMPTA.SI`, dividint pel total de dies per obtenir la freqüència relativa.
- Hem detectat un problema metodològic: barrejar hivern i estiu dilueix el fenomen que volem estudiar.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 1 amb R](../r/01_variable_dicotomica.md).

**Següent pas (Activitat 2):** aprendrem a filtrar les dades perquè es quedin només amb els mesos d'estiu, abans de tornar a construir la taula de freqüències.
