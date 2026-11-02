# Activitat 2 — Filtrar: quedem-nos només amb l'estiu

*Laboratori · Google Sheets · Relacionat amb [Bloc 1 — Taules de freqüència](../../teoria/01_taules_frequencia.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat2_Filtrar_Mesos_Estiu_Sheets.pdf){ .md-button }

## Context

Seguim treballant amb el registre diari de Nulles/Valls (1950–2025) i amb la nostra variable "nit tropical" (TN ≥ 20 ºC), creada a l'Activitat 1. Allà vam detectar un problema: si calculem el percentatge de nits tropicals sobre **l'any sencer**, el resultat queda "diluït" perquè inclou mesos (desembre, gener...) on el fenomen és pràcticament impossible a casa nostra.

La solució és **filtrar**: quedar-nos únicament amb les files que ens interessen, en aquest cas els mesos d'estiu. En aquest projecte definim **estiu** com els mesos de **juny a setembre (mesos 6, 7, 8 i 9)**. Pot semblar una definició una mica més àmplia que l'estiu "oficial" (que a l'hemisferi nord comença el 21 de juny), però inclou el juny sencer perquè és quan comencen a aparèixer les primeres nits tropicals amb regularitat, i deixem fora l'octubre perquè les nits ja solen refrescar-se prou.

**Filtrar** és una de les operacions més bàsiques —i més utilitzades— en qualsevol anàlisi de dades: gairebé sempre, abans de calcular res, cal decidir *amb quin subconjunt de les dades* farem els càlculs.

## Objectius

- Entendre què significa **filtrar** una taula de dades i per què sovint és un pas necessari abans de calcular freqüències, mitjanes, etc.
- Aprendre a filtrar per **múltiples valors possibles** d'una columna (mes 6, 7, 8 o 9) amb la funció `FILTRA` de Google Sheets i l'operador `+`.
- Reconstruir la taula de freqüències de "nit tropical" (Activitat 1) però ara **només amb dades d'estiu**, i comparar el resultat.

## Treballem amb Google Sheets

Partim de les dades que ja vas importar a l'Activitat 0: les columnes `A` a `F` són `ANY`, `MES`, `DIA`, `PPT`, `TX` i `TN`.

### Pas 1 — Filtrar per múltiples valors: `FILTRA`

La funció de Sheets que ens permet quedar-nos només amb les files que compleixen una condició és `FILTRA`. Per quedar-nos amb els mesos d'estiu (columna `B` = `MES`):

```
=FILTRA(A2:F27760; (B2:B27760=6) + (B2:B27760=7) + (B2:B27760=8) + (B2:B27760=9))
```

**Explicació:**

- `FILTRA(rang; condició)`: retorna només les files del `rang` on la `condició` és certa (diferent de zero).
- `A2:F27760`: el rang de dades que volem filtrar (ajusta el número de fila final al nombre real de files del teu full).
- `(B2:B27760=6) + (B2:B27760=7) + (B2:B27760=8) + (B2:B27760=9)`: cada comparació, per exemple `(B2:B27760=6)`, dona una columna de `VERTADER`/`FALS`, i Sheets tracta aquests valors com a 1/0 quan se sumen. Si **sumem** les quatre comparacions amb `+`, obtenim un valor diferent de zero (és a dir, "cert" per a `FILTRA`) quan el mes és el 6, el 7, el 8 **o** el 9. Si fèiem servir la funció `I` (o el producte `*`) en comptes de `+`, exigiríem que es complissin totes les condicions alhora, cosa que mai passaria (un mes no pot ser 6 i 7 a la vegada).

Aquesta fórmula genera automàticament una taula nova amb només les files d'estiu, sense haver de tocar res manualment (a diferència del filtre manual que vam fer servir a l'Activitat 1).

!!! note "On escriure la fórmula"

    Escriu la fórmula a la cel·la `A2` d'un full nou (per exemple, un full anomenat `estiu`), amb les cel·les de sota i de la dreta buides, perquè el resultat s'hi pugui estendre. Com que les dades són en un altre full, davant de cada rang hauràs d'indicar el nom del full on són (per exemple, `dades!A2:F27760`). Copia també els encapçalaments (`ANY`, `MES`, `DIA`, `PPT`, `TX`, `TN`) a la fila 1 del full nou.

### Pas 2 — Refer la variable "nit tropical" sobre les dades d'estiu

Al full amb les dades d'estiu, la temperatura mínima (`TN`) és a la columna `F`. A la columna `G`, a partir de `G2`, escriu la mateixa fórmula `SI` de l'Activitat 1 i arrossega-la fins a l'última fila de dades:

```
=SI(F2>=20; "Sí"; "No")
```

La lògica no canvia respecte de l'Activitat 1, només canvia **el conjunt de dades de partida**. Aquesta és una idea important: un cop tens un procediment que funciona, el pots reaplicar a dades diferents sense reescriure'l des de zero.

### Pas 3 — La taula de freqüències d'estiu

Amb les dades d'estiu hi ha 9.272 files (76 anys complets × 122 dies d'estiu cadascun, aproximadament), de la fila 2 a la fila 9273. Fes servir `COMPTA.SI` i `COMPTA` com a l'Activitat 1:

```
=COMPTA.SI(G2:G9273; "Sí")
=COMPTA.SI(G2:G9273; "No")
=COMPTA(F2:F9273)
```

**Explicació:**

- `COMPTA.SI(rang; criteri)`: compta quantes cel·les del rang compleixen el criteri. Les dues primeres fórmules donen les freqüències absolutes $n_i$ de "Sí" i "No".
- `COMPTA(F2:F9273)`: compta quantes cel·les de la columna `F` contenen un número, és a dir, el total de nits d'estiu. Hauria de donar **9.272**.
- Per obtenir la freqüència relativa, divideix cada recompte pel total: `=COMPTA.SI(G2:G9273; "Sí") / COMPTA(F2:F9273)`.

## Comparem els resultats: any sencer vs. només estiu

Amb les dades **d'estiu de tota la sèrie (1950–2025)**, la taula de freqüències de "nit tropical" (n = 9.272 nits d'estiu) queda:

| Nit tropical? (només estiu) | $n_i$ | $f_i$ | $f_i$ (%) |
|---|---|---|---|
| No | 8.245 | 0,889 | 88,9% |
| Sí | 1.027 | 0,111 | 11,1% |
| **Total** | **9.272** | **1,00** | **100%** |

**Interpretació:** un 11,1% de les nits d'estiu (juny–setembre) de tota la sèrie 1950–2025 han estat tropicals. Compara aquest valor amb el 5,7% que havíem obtingut a l'Activitat 1 fent servir l'any 2020 sencer (hivern inclòs): el percentatge puja perquè ara el denominador (el "total") ja no inclou dies on el fenomen és impossible. Aquest és exactament l'efecte que sospitàvem: **filtrar abans de calcular canvia el resultat**, i normalment el fa més representatiu del que volem estudiar de debò.

## Per practicar

a) Calcula el percentatge de nits tropicals només per al mes de **juliol** de tota la sèrie. És més alt o més baix que l'11,1% del conjunt juny–setembre? Per què creus que passa això? *Pista: amb les dades d'estiu, `COMPTA.SI.CONJ(B2:B9273; 7; F2:F9273; ">=20")` compta les nits tropicals de juliol, i `COMPTA.SI(B2:B9273; 7)` en compta el total.*

b) Al full amb les dades d'estiu, `MES` només pot valer 6, 7, 8 o 9 (ja hem filtrat). Comprova-ho amb `COMPTA.SI(B2:B9273; 6)`, i el mateix amb 7, 8 i 9: hauries d'obtenir quatre recomptes, un per mes, i la seva suma ha de ser 9.272.

c) Reflexiona: si volguéssim estudiar les **glaçades** (nits amb TN ≤ 0 ºC) en lloc de les nits tropicals, per quins mesos hauria de filtrar les dades? Escriu la fórmula `FILTRA` que ho faria, seguint l'estructura del Pas 1.

## Resum de l'activitat

- Hem après a **filtrar** una taula de dades per quedar-nos només amb un subconjunt (els mesos d'estiu), amb `FILTRA` i sumant condicions amb `+`.
- Hem vist que triar bé el conjunt de dades sobre el qual calculem (filtrar abans de calcular) és tan important com el càlcul en si mateix.
- Hem reconstruït la taula de freqüències de "nit tropical" amb dades ja filtrades, i n'hem comparat el resultat amb el de l'Activitat 1.

**Vols fer-ho amb R?** Hi ha una versió opcional: [Activitat 2 amb R](../r/02_filtrar_mesos_estiu.md).

**Següent pas (Activitat 3):** la temperatura mínima (`TN`) és una variable contínua; en lloc de reduir-la a Sí/No, aprendrem a construir-ne una taula de freqüències **amb intervals**, tal com vam veure al Bloc 1 amb l'exemple de les alçades.
