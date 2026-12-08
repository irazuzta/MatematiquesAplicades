# Bloc 6 — Dues variables: la recta de regressió

[:material-file-pdf-box: Descarrega la presentació (PDF)](../assets/presentacions/Bloc6_Teoria_Recta_Regressio.pdf){ .md-button }

Fins ara hem estudiat **una sola variable** cada vegada: les notes d'una classe, les alçades, les nits tropicals d'un estiu. Però sovint ens interessa saber si **dues variables van lligades**: si els alumnes que estudien més hores treuen millors notes, si quan puja la temperatura augmenta el consum d'aigua, o si el nombre de nits tropicals ha anat creixent amb els anys. La **recta de regressió** i el **coeficient de correlació** serveixen per respondre aquestes preguntes amb números.

## 1. Dues variables: el núvol de punts

!!! abstract "Definició: variable bidimensional i diagrama de dispersió"

    Quan de cada individu mesurem **dues variables** $x$ i $y$, obtenim una llista de parelles $(x_1,y_1),\ (x_2,y_2),\ \dots,\ (x_n,y_n)$.

    Si dibuixem cada parella com un punt d'un pla, obtenim el **diagrama de dispersió** (o **núvol de punts**). La variable $x$ és la que fem servir per **predir** i la variable $y$ és la que volem **predir**.

Amb el núvol de punts podem veure si hi ha relació entre les dues variables. Hi ha tres possibilitats: els punts **pugen** (quan $x$ augmenta, $y$ també), els punts **baixen** (quan $x$ augmenta, $y$ disminueix) o els punts **no segueixen cap direcció**.

## 2. Què és la recta de regressió i per a què serveix

!!! abstract "Definició: recta de regressió"

    La **recta de regressió** de $y$ sobre $x$ és la recta

    $$
    y = a + b\,x
    $$

    que passa **el més a prop possible** del conjunt de punts del núvol. Els seus dos números tenen un significat concret:

    - $b$ és el **pendent**: quantes unitats augmenta (o disminueix, si és negatiu) $y$ quan $x$ augmenta **1 unitat**.
    - $a$ és l'**ordenada a l'origen**: el valor que la recta prediu per a $x=0$.

**Per a què serveix?** Per **predir** el valor de $y$ d'un individu del qual només coneixem $x$: n'hi ha prou amb substituir $x$ a l'equació de la recta.

!!! note "Què vol dir «el més a prop possible»?"

    Per a cada punt, l'**error** és la distància **vertical** entre el punt i la recta (els segments taronges del dibuix). Aquest és el dibuix amb les dades de l'exemple de l'apartat 3:

    ![Errors verticals entre els punts i la recta de regressió](../assets/imatges/fig6_errors.png)

    De rectes que passin pel mig del núvol n'hi ha moltes. La de regressió és la que fa **mínima la suma dels quadrats d'aquests errors**. Elevem els errors al quadrat perquè els de dalt i els de baix no es compensin, com a la variança. Aquí no cal demostrar res: ens quedem amb les fórmules.

## 3. Com es calcula

Necessitem una mesura de com varien **juntes** les dues variables.

!!! abstract "Definició: covariància"

    La **covariància** de $x$ i $y$ és la mitjana dels productes de les desviacions respecte a les mitjanes:

    $$
    s_{xy} = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n}
    $$

    El signe de la covariància ens diu en quina direcció va el núvol:

    - Si $s_{xy}>0$: quan $x$ augmenta, $y$ **augmenta** també. El núvol **puja**.
    - Si $s_{xy}<0$: quan $x$ augmenta, $y$ **disminueix**. El núvol **baixa**.

    Això passa perquè cada producte $(x_i-\bar{x})(y_i-\bar{y})$ és positiu si $x_i$ i $y_i$ estan tots dos per sobre de la seva mitjana (o tots dos per sota), i negatiu si un està per sobre i l'altre per sota.

!!! info "Notació"

    $\bar{x}$ i $\bar{y}$ són les mitjanes; $s_x$ i $s_y$, les desviacions típiques (dividint entre $n$, com al Bloc 4); $s_x^2$ i $s_y^2$, les variàncies; $s_{xy}$, la covariància.

!!! tip "Propietat: fórmules de la recta de regressió"

    $$
    b = \frac{s_{xy}}{s_x^2} \qquad\qquad a = \bar{y} - b\,\bar{x}
    $$

    La segona fórmula vol dir que la recta **passa sempre pel punt de mitjanes** $(\bar{x},\bar{y})$.

!!! note "Una manera més còmoda de calcular-ho"

    Hi ha una altra manera de calcular la covariància i les variàncies, sense la taula de desviacions: es fa la mitjana dels productes $x_i y_i$ (o dels quadrats $x_i^2$) i s'hi resta el producte de les mitjanes (o el quadrat de la mitjana):

    $$
    s_{xy} = \frac{\sum x_i y_i}{n} - \bar{x}\,\bar{y} \qquad\qquad s_x^2 = \frac{\sum x_i^2}{n} - \bar{x}^2
    $$

    (i, de la mateixa manera, $s_y^2 = \dfrac{\sum y_i^2}{n} - \bar{y}^2$). A l'exemple de sota: $s_{xy}=\dfrac{88}{5}-3\cdot5=2{,}6$, el mateix valor que amb la taula.

Els passos són sempre els mateixos: calcular les dues mitjanes, les desviacions $x_i-\bar{x}$ i $y_i-\bar{y}$, i omplir una taula.

!!! example "**Exemple:** hores d'estudi i nota de 5 alumnes"

    Per abreujar, escrivim $d_x=x_i-\bar{x}$ i $d_y=y_i-\bar{y}$.

    | $x_i$ (hores) | $y_i$ (nota) | $d_x$ | $d_y$ | $d_x\cdot d_y$ | $d_x^2$ | $d_y^2$ |
    |---|---|---|---|---|---|---|
    | 1 | 2 | −2 | −3 | 6 | 4 | 9 |
    | 2 | 4 | −1 | −1 | 1 | 1 | 1 |
    | 3 | 5 | 0 | 0 | 0 | 0 | 0 |
    | 4 | 7 | 1 | 2 | 2 | 1 | 4 |
    | 5 | 7 | 2 | 2 | 4 | 4 | 4 |
    | **Suma** | 15 | 25 | | | **13** | **10** | **18** |

    Mitjanes: $\bar{x}=\dfrac{15}{5}=3$ i $\bar{y}=\dfrac{25}{5}=5$.

    Covariància i variàncies (dividim entre $n=5$):

    $$
    s_{xy}=\frac{13}{5}=2{,}6 \qquad s_x^2=\frac{10}{5}=2 \qquad s_y^2=\frac{18}{5}=3{,}6
    $$

    Pendent i ordenada:

    $$
    b=\frac{s_{xy}}{s_x^2}=\frac{2{,}6}{2}=\mathbf{1{,}3} \qquad\quad a=\bar{y}-b\,\bar{x}=5-1{,}3\cdot 3=\mathbf{1{,}1}
    $$

    La recta de regressió és $\ y = 1{,}1 + 1{,}3\,x$. El pendent diu que, **de mitjana, cada hora d'estudi més va associada a 1,3 punts més de nota**.

    ![Diagrama de dispersió de les hores d'estudi i la nota, amb la recta de regressió](../assets/imatges/fig6_hores_nota.png)

## 4. El coeficient de correlació $r$: com de bona és la recta?

La recta sempre es pot calcular, però no sempre serveix per predir bé. Si els punts estan molt dispersos, la recta és una aproximació poc bona. Necessitem un número que digui **fins a quin punt els punts segueixen una recta**.

!!! abstract "Definició: coeficient de correlació lineal"

    $$
    r = \frac{s_{xy}}{s_x\,s_y}
    $$

!!! tip "Propietat: com s'interpreta $r$"

    - $r$ **no té unitats** i sempre està entre $-1$ i $1$.
    - El **signe** de $r$ és el del pendent: $r>0$, el núvol puja (correlació **positiva**); $r<0$, el núvol baixa (correlació **negativa**).
    - Com més a prop de $1$ o de $-1$, **més alineats** estan els punts i millors són les prediccions. Si $r=1$ o $r=-1$, tots els punts són exactament sobre la recta.
    - Si $r$ és a prop de $0$, **no hi ha relació lineal**: el núvol no té una direcció clara i la recta no serveix per predir.

    | Valor de $\lvert r\rvert$ | Relació lineal |
    |---|---|
    | entre 0,8 i 1 | forta |
    | entre 0,5 i 0,8 | moderada |
    | entre 0,2 i 0,5 | feble |
    | menor que 0,2 | pràcticament inexistent |

    Aquests llindars són orientatius, no una regla exacta.

![Quatre núvols de punts amb correlacions 0,95, 0,6, 0 i −0,9](../assets/imatges/fig6_correlacions.png)

!!! example "**Exemple:** el coeficient de correlació de les hores d'estudi"

    Amb les dades de l'exemple anterior, $s_x=\sqrt{2}\approx1{,}414$ i $s_y=\sqrt{3{,}6}\approx1{,}897$:

    $$
    r=\frac{s_{xy}}{s_x\,s_y}=\frac{2{,}6}{1{,}414\cdot1{,}897}\approx\mathbf{0{,}97}
    $$

    La correlació és **positiva i molt forta**: els punts estan quasi alineats i la recta és molt fiable.

!!! note "El quadrat de $r$"

    El número $r^2$ s'anomena **coeficient de determinació** i es llegeix en percentatge: indica **quina part de la variació de $y$ queda explicada per la recta**. A l'exemple, $r^2=0{,}97^2\approx0{,}94$: la recta explica un 94 % de la variació de les notes; l'altre 6 % és degut a altres factors.

    A més, hi ha una altra manera d'obtenir el pendent: $b = r\cdot\dfrac{s_y}{s_x}$.

## 5. Per predir: com i amb quins límits

Per predir, substituïm a l'equació. A l'exemple, un alumne que estudia $x=3{,}5$ hores:

$$
\hat{y} = 1{,}1 + 1{,}3\cdot 3{,}5 = 5{,}65
$$

(escrivim $\hat{y}$ per indicar que és un valor **previst**, no mesurat). Hi ha tres precaucions que cal tenir sempre presents.

!!! warning "Error habitual: predir fora del rang de les dades"

    La recta només és fiable per a valors de $x$ **dins l'interval de les dades** (aquí, entre 1 i 5 hores). Si fem servir la recta amb $x=20$ hores, obtindríem $1{,}1+1{,}3\cdot20=27{,}1$ punts de nota: un resultat impossible. Predir fora del rang s'anomena **extrapolació** i dona resultats poc fiables.

!!! warning "Error habitual: confondre correlació amb causa"

    Que dues variables estiguin molt correlacionades **no prova** que una sigui la causa de l'altra. Pot ser que totes dues depenguin d'una tercera. Per exemple, a l'estiu augmenten tant les vendes de gelats com el nombre de banyistes a la platja: les dues variables pugen alhora, però comprar un gelat no fa que vingui més gent.

!!! warning "Error habitual: pensar que $r\approx0$ vol dir que no hi ha cap relació"

    $r$ només mesura la **relació en forma de recta**. Si els punts dibuixen una corba (per exemple, una paràbola), $r$ pot ser proper a $0$ tot i que la relació sigui molt clara. Per això **cal sempre mirar primer el diagrama de dispersió**. A més, un sol valor atípic pot canviar molt la recta i el valor de $r$.

## 6. Exemple amb dades reals: les nits tropicals a Nulles

Tornem al fil conductor del curs, el registre de l'estació de Nulles/Valls. Per a cada estiu (juny–setembre) dels **76 anys** de 1950 a 2025 comptem les nits tropicals ($TN\ge20$ ºC).

- Variable $x$: els **anys transcorreguts des de 1950** (0 per a 1950, 1 per a 1951, ..., 75 per a 2025).
- Variable $y$: el **nombre de nits tropicals** de l'estiu.

Amb tots els parells calculem (el càlcul és el mateix que a l'exemple anterior, però amb 76 files; l'activitat de laboratori el fa amb el full de càlcul):

| $\bar{x}$ | $\bar{y}$ | $s_x$ | $s_y$ | $s_{xy}$ |
|---|---|---|---|---|
| 37,5 anys | 13,51 nits | 21,94 anys | 11,00 nits | 154,27 |

$$
b=\frac{s_{xy}}{s_x^2}=\frac{154{,}27}{21{,}94^2}\approx\mathbf{0{,}32} \qquad a=13{,}51-0{,}32\cdot37{,}5\approx\mathbf{1{,}49} \qquad r=\frac{154{,}27}{21{,}94\cdot11{,}00}\approx\mathbf{0{,}64}
$$

La recta és $\ y = 1{,}49 + 0{,}32\,x$.

![Nits tropicals per estiu a Nulles, 1950–2025, amb la recta de regressió](../assets/imatges/fig6_nulles.png)

**Com es llegeix?**

- **Pendent** $b=0{,}32$: de mitjana, cada any hi ha **0,32 nits tropicals més** que l'anterior; cada 10 anys, unes **3,2 nits més**.
- **Ordenada** $a=1{,}49$: la recta prediu poc més d'una nit tropical a l'estiu de 1950 ($x=0$).
- **Correlació** $r=0{,}64$: positiva i **moderada**. La tendència a l'alça és clara, però els punts es dispersen molt al voltant de la recta.
- **Determinació** $r^2\approx0{,}41$: la recta explica aproximadament el **41 %** de la variació d'un estiu a l'altre; la resta és variabilitat pròpia de cada any (per exemple, el 2003 en va tenir 42 i el 2002 només 5).

**Prediccions.** Per a l'any 2000 ($x=50$) la recta dona $1{,}49+0{,}32\cdot50\approx17{,}5$ nits, i el valor real va ser 13: una predicció **dins del rang**, amb un error visible, coherent amb un $r$ moderat. Per a l'any 2030 ($x=80$) obtindríem unes 27 nits, però aquest valor és una **extrapolació** i s'ha de prendre només com una indicació.

!!! note "Per què comptem els anys des de 1950?"

    Si fem servir directament l'any (1950, 1951, ...), el pendent i $r$ són **els mateixos**, però l'ordenada surt $a\approx-623{,}6$, que no té cap sentit pràctic (seria el valor de l'any 0). Comptant els anys des de 1950, l'ordenada és el valor previst per al primer any de la sèrie.

## Taula resum

| Concepte | Fórmula o idea | Per a què serveix |
|---|---|---|
| Diagrama de dispersió | punts $(x_i,y_i)$ | Veure si hi ha relació i de quin tipus |
| Covariància $s_{xy}$ | $\dfrac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n}$ | Mesurar com varien juntes $x$ i $y$ (signe = direcció) |
| Pendent $b$ | $\dfrac{s_{xy}}{s_x^2}$ | Quant canvia $y$ quan $x$ augmenta 1 unitat |
| Ordenada $a$ | $\bar{y}-b\,\bar{x}$ | Valor previst per a $x=0$ |
| Recta de regressió | $y=a+b\,x$ | Predir $y$ a partir de $x$ (dins del rang de dades) |
| Coeficient $r$ | $\dfrac{s_{xy}}{s_x\,s_y}$, entre $-1$ i $1$ | Signe i força de la relació lineal |
| $r^2$ | percentatge | Part de la variació de $y$ explicada per la recta |

Amb aquest bloc tanquem el recorregut de l'estadística descriptiva: hem passat de resumir **una variable** (taules, gràfics, centre, dispersió i posició) a estudiar la **relació entre dues variables**. A l'[activitat 12 del laboratori](../laboratori/sheets/12_recta_regressio_nits_tropicals.md) ho aplicaràs amb el full de càlcul a les dades reals de Nulles.
