# Activitat 12 — Recta de regressió: tendència de les nits tropicals

*Laboratori · Google Sheets · Relacionat amb [Bloc 6 — La recta de regressió](../../teoria/06_regressio_lineal.md)*

[:material-file-pdf-box: Descarrega l'activitat (PDF)](../../assets/laboratori/sheets/Activitat12_Recta_Regressio_Sheets.pdf){ .md-button }

## Context

Fins ara hem descrit les nits tropicals per dècades. Ara volem una cosa més concreta: **quantes nits tropicals més hi ha cada any, de mitjana?** Per respondre-ho dibuixarem un núvol de punts (any, nits tropicals) i hi ajustarem una **recta de regressió**.

## Objectius

- Fer un **diagrama de dispersió** amb les nits tropicals de cada estiu.
- Calcular la recta de regressió i el coeficient de correlació **amb les fórmules del Bloc 6**.
- Comprovar-ho amb les funcions de Sheets i amb la **línia de tendència** del gràfic.
- Interpretar el pendent i $r$, i fer una predicció (sabent quan no és fiable).

## Treballem amb Google Sheets

### Pas 0 — Les dades

Fem servir la pestanya `anual` de les Activitats 8 i 9: els anys 1950–2025 a la columna `A` (files 2–77) i, a la `B`, les nits tropicals de cada estiu. Si no la tens, escriu els anys a la columna `A` i, a `B2`:

```
=COMPTA.SI.CONJ(Dades!A:A; A2; Dades!B:B; ">=6"; Dades!B:B; "<=9"; Dades!F:F; ">=20")
```

i arrossega-la fins a la fila 77.

Afegim una columna nova: els **anys des de 1950**. Amb aquesta variable, l'ordenada de la recta tindrà sentit (és el valor previst per a l'any 1950). A `C1` escriu `t` i, a `C2`:

```
=A2-1950
```

(arrossega fins a la fila 77). Ara $x$ és la columna `C` (de 0 a 75) i $y$ és la columna `B`.

### Pas 1 — El diagrama de dispersió

1. Selecciona les columnes `C` i `B` (si no són veïnes, selecciona `C1:C77` i, amb **Ctrl**, `B1:B77`).
2. **Inserir → Gràfic**. A l'editor de gràfics, tria el tipus **Gràfic de dispersió**.
3. Comprova que l'eix horitzontal és `t` i el vertical, les nits tropicals. Posa-hi títol i noms d'eixos.

![Diagrama de dispersió de les nits tropicals (aspecte orientatiu)](../../assets/laboratori/imatges/fig12_dispersio.png)

*Aspecte orientatiu del gràfic (la línia vermella és el que afegirem al Pas 4).*

**Primera mirada:** els punts pugen d'esquerra a dreta, però amb molta dispersió. Anota què veus: la relació és positiva o negativa? Els punts estan molt alineats?

### Pas 2 — Calculem la recta amb les fórmules del Bloc 6

A la columna `D`, escriu `producte` a `D1` i calcula, a cada fila, el producte de les desviacions $(x_i-\bar{x})(y_i-\bar{y})$. Per fer-ho, primer cal tenir les mitjanes en dues cel·les. A la columna `H` escriu aquests càlculs (les etiquetes a la `G`):

```
G2:  mitjana x      H2:  =MITJANA(C2:C77)
G3:  mitjana y      H3:  =MITJANA(B2:B77)
G4:  desv. típica x H4:  =DESVEST.P(C2:C77)
G5:  desv. típica y H5:  =DESVEST.P(B2:B77)
```

Ara, a `D2`:

```
=(C2-$H$2)*(B2-$H$3)
```

i arrossega fins a la fila 77. La covariància és la mitjana d'aquesta columna. Continua a la columna `H`:

```
G6:  covariància s_xy   H6:  =MITJANA(D2:D77)
G7:  pendent b          H7:  =H6/H4^2
G8:  ordenada a         H8:  =H3-H7*H2
G9:  correlació r       H9:  =H6/(H4*H5)
G10: r al quadrat       H10: =H9^2
```

**Explicació:** són exactament les fórmules del Bloc 6: $s_{xy}$ és la mitjana dels productes de desviacions, $b=\dfrac{s_{xy}}{s_x^2}$, $a=\bar{y}-b\,\bar{x}$ i $r=\dfrac{s_{xy}}{s_x\,s_y}$. Fem servir `DESVEST.P` perquè al curs la desviació típica divideix entre $n$.

**Has d'obtenir:**

| Cel·la | Valor |
|---|---|
| $\bar{x}$ | 37,5 |
| $\bar{y}$ | 13,51 |
| $s_x$ | 21,94 |
| $s_y$ | 11,00 |
| $s_{xy}$ | 154,27 |
| $b$ | 0,3206 |
| $a$ | 1,492 |
| $r$ | 0,6392 |
| $r^2$ | 0,4086 |

La recta és $\ y = 1{,}49 + 0{,}32\,x$.

### Pas 3 — Comprovem-ho amb les funcions de Sheets

Sheets ja té funcions que fan aquests càlculs directament. Escriu-les en cel·les lliures i comprova que donen els mateixos valors:

```
=PENDENT(B2:B77; C2:C77)
=INTERSECCIÓ.EIX(B2:B77; C2:C77)
=COEF.CORREL(B2:B77; C2:C77)
```

Atenció a l'**ordre dels arguments**: primer els valors de $y$ i després els de $x$. Si el teu Sheets està en anglès, les funcions són `SLOPE`, `INTERCEPT` i `CORREL`. Si no trobes algun nom en català, escriu `=PEND` o `=COEF` a una cel·la i fes servir els suggeriments que et mostra Sheets.

### Pas 4 — La línia de tendència al gràfic

1. Fes doble clic al gràfic per obrir l'editor i vés a **Personalitza → Sèrie**.
2. Activa la casella **Línia de tendència**.
3. A **Etiqueta**, tria **Utilitza l'equació** i activa **Mostra R²**.

El gràfic dibuixa la recta i en mostra l'equació i el valor de $R^2$. Han de coincidir amb el que has calculat: pendent $0{,}32$ i $R^2\approx0{,}41$ (que és $r^2$).

### Pas 5 — Predicció i residu

Amb l'equació podem predir. Per a l'any 2000 ($t=50$):

```
=H8 + H7*50
```

Surten unes **17,5 nits tropicals** previstes. El valor real va ser **13**, és a dir, la recta s'equivoca en unes 4,5 nits: és normal amb $r\approx0{,}64$.

Per al 2003 ($t=53$) la recta prediu unes 18,5 nits i en va haver-hi **42**: un any molt per sobre de la tendència.

Si provem amb $t=80$ (l'any 2030) surten unes 27 nits, però és una **extrapolació**: l'hem de prendre només com una indicació.

## Interpretació

Respon amb frases curtes i amb números:

- **Pendent:** què vol dir $b=0{,}32$? Quantes nits tropicals més, de mitjana, cada 10 anys?
- **Correlació:** què indica $r=0{,}64$? És una relació forta, moderada o feble?
- **$r^2$:** quin percentatge de la variació de les nits tropicals explica la recta? Què explica la resta?
- **Precaució:** per què no podem dir que «passar els anys» és la causa de les nits tropicals? Quin altre factor hi ha al darrere?

## Per practicar

a) Fes el mateix amb la **temperatura mínima mitjana de cada estiu** (en comptes de les nits tropicals). Afegeix una columna amb:

```
=MITJANA.SI.CONJ(Dades!F:F; Dades!A:A; A2; Dades!B:B; ">=6"; Dades!B:B; "<=9")
```

Has d'obtenir $b\approx0{,}026$ ºC per any (uns **0,26 ºC cada 10 anys**), $a\approx15{,}6$ ºC i $r\approx0{,}60$.

b) Calcula la recta només amb els **cinc últims estius** (2021–2025, amb $x=0,1,2,3,4$). Han de sortir $b=2{,}8$ i $r\approx0{,}50$, com a l'exercici 6.6. Per què és tan diferent del pendent de tota la sèrie (0,32)?

c) Fes la recta només amb **1950–1985** ($t=0$ a $35$) i després només amb **1986–2025**. Compara els pendents (surten aproximadament $-0{,}24$ i $0{,}62$ nits per any). Què et diu de la tendència?

## Resum de l'activitat

- El **diagrama de dispersió** mostra de seguida si dues variables van lligades.
- La recta de regressió es calcula amb $b=\dfrac{s_{xy}}{s_x^2}$ i $a=\bar{y}-b\,\bar{x}$; a Sheets, també amb `PENDENT`, `INTERSECCIÓ.EIX` i la **línia de tendència**.
- A Nulles, les nits tropicals augmenten **0,32 nits per any** (uns 3 cada 10 anys), amb $r=0{,}64$: relació positiva moderada.
- Una predicció només és fiable **dins del rang de dades**, i que dues variables evolucionin juntes **no prova** una relació de causa i efecte.
