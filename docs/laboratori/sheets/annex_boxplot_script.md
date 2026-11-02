# Annex — Script del boxplot

*Laboratori · Google Sheets · Eina per a les activitats 10 i 11*

[:material-download: Descarrega el script (boxplot.gs)](../../assets/laboratori/boxplot.gs){ .md-button }

Google Sheets no té diagrama de caixa. Aquest petit programa (en **Google Apps Script**, el llenguatge de scripts integrat a Sheets) fa dues coses: **calcula** el resum de cada grup (mínim, Q1, mediana, Q3, màxim, límits, bigotis i atípics) amb la **definició de quartils del curs**, i **dibuixa** el boxplot.

## Instal·lació (una sola vegada per full)

1. Obre el full de càlcul amb les teves dades.
2. Al menú, tria **Extensions → Apps Script**. S'obre un editor en una pestanya nova.
3. Esborra el codi que hi ha a l'editor i **enganxa-hi el codi de més avall** (utilitza el botó de copiar).
4. Prem la icona de **desar** (o `Ctrl+S`) i, si et demana un nom, escriu-hi `Boxplot`.
5. Torna al full i **recarrega la pàgina**. Al menú apareixerà un apartat nou: **Boxplot**.

La primera vegada que l'executis, Google et demanarà **permís** per fer-lo servir. Segueix els passos de la finestra («Revisa els permisos» i tria el teu compte). Pot aparèixer un avís de «aplicació no verificada»: és normal, perquè el script és teu; tria **Configuració avançada** i **Ves a Boxplot (no segur)**. El script només llegeix la selecció i escriu en una pestanya nova del mateix full.

!!! warning "Comptes de centre educatiu"

    Alguns centres limiten els scripts als comptes d'alumne. Si no et deixa autoritzar-lo, usa el mateix full amb el compte del professor o fes servir la pestanya de càlculs a mà (Pas 5 de l'Activitat 10).

## Com s'utilitza

1. Prepara una taula de **dues columnes**: la primera amb el **grup** (per exemple, la dècada) i la segona amb el **valor** (per exemple, la `TN`). La **primera fila** ha de ser la capçalera.
2. **Selecciona** tota la taula, capçalera inclosa.
3. Al menú, tria **Boxplot → Crea el boxplot de la selecció**.

Si selecciones **una sola columna** de valors (amb capçalera), el script dibuixa **una sola caixa** amb tot el conjunt.

El resultat és una pestanya nova, `boxplot_calculs`, amb:

- la **taula de càlculs** (columnes `A` a `N`): grup, nombre de dades, mínim, Q1, mediana, Q3, màxim, IQR, límits, bigotis i nombre d'atípics baixos i alts;
- les **columnes del gràfic** (columnes `P` a `U`): les restes que apila el gràfic, escrites com a fórmules;
- el **gràfic** del boxplot, a sota de la taula.

!!! note "Què no fa"

    - **No dibuixa els valors atípics** com a punts: els pots llegir a les columnes *Atípics baixos* i *Atípics alts* de la taula.
    - **No dibuixa la línia dels 20 ºC** ni cap altra referència: l'has d'afegir tu al gràfic, si la vols.
    - El nom del grup es guarda com a text, i els grups surten **en l'ordre en què apareixen** a la taula.

## Com funciona (resum)

- **Quartils.** Per a un grup de $n$ valors ordenats, el quartil de proporció $p$ és el valor que ocupa la posició $\lceil n \cdot p \rceil$. És la definició del Bloc 5: *el primer valor $x_i$ tal que $N_i / N \ge p$*. A diferència de `QUARTIL` de Sheets, **no interpola**.
- **Límits i bigotis.** Límit inferior = $Q_1 - 1{,}5 \cdot IQR$ i límit superior = $Q_3 + 1{,}5 \cdot IQR$. El bigoti inferior és el valor més petit que no és inferior al límit; el superior, el més gran que no el supera.
- **Gràfic.** Columnes apilades amb cinc trams (base invisible, bigoti inferior, Q1 → mediana, mediana → Q3 i bigoti superior). Veure el Pas 5 de l'[Activitat 10](10_percentils_quartils_boxplot.md).

## El codi

```javascript
/**
 * Boxplot per grups a Google Sheets
 * ---------------------------------
 * Selecciona una taula de dues columnes (grup | valor) amb la capçalera inclosa,
 * i executa  Boxplot > Crea el boxplot de la selecció.
 * Si només selecciones una columna, es dibuixa una sola caixa.
 *
 * El script:
 *   1. calcula, per a cada grup, el mínim, Q1, la mediana, Q3 i el màxim
 *      (quartils segons la definició del curs: el primer valor xi amb Ni/N >= p),
 *      l'IQR, els límits Q1 - 1,5·IQR i Q3 + 1,5·IQR, els bigotis i els atípics;
 *   2. ho escriu a la pestanya "boxplot_calculs";
 *   3. dibuixa el gràfic de columnes apilades que representa el boxplot.
 */

function onOpen() {
  SpreadsheetApp.getUi()
    .createMenu('Boxplot')
    .addItem('Crea el boxplot de la selecció', 'creaBoxplot')
    .addToUi();
}

/* ---------- Càlcul (no toca el full) ---------- */

// Quantil segons la definició del curs: primer valor ordenat amb Ni/N >= p.
function quantil(ordenats, p) {
  var n = ordenats.length;
  var k = Math.ceil(n * p - 1e-9);   // posició (1..n); 1e-9 evita errors de coma flotant
  if (k < 1) k = 1;
  return ordenats[k - 1];
}

// grups: [{nom: 'text', valors: [nombres]}, ...]
function calculaBoxplot(grups) {
  return grups.map(function (g) {
    var v = g.valors.slice().sort(function (a, b) { return a - b; });
    var q1 = quantil(v, 0.25);
    var med = quantil(v, 0.5);
    var q3 = quantil(v, 0.75);
    var iqr = q3 - q1;
    var li = q1 - 1.5 * iqr;
    var ls = q3 + 1.5 * iqr;
    var dins = v.filter(function (x) { return x >= li && x <= ls; });
    return {
      grup: g.nom,
      n: v.length,
      min: v[0],
      q1: q1,
      mediana: med,
      q3: q3,
      max: v[v.length - 1],
      iqr: iqr,
      limitInf: li,
      limitSup: ls,
      bigotiInf: dins[0],
      bigotiSup: dins[dins.length - 1],
      atipicsBaixos: v.filter(function (x) { return x < li; }).length,
      atipicsAlts: v.filter(function (x) { return x > ls; }).length
    };
  });
}

// Llegeix la selecció i la converteix en grups (en l'ordre en què apareixen).
function llegeixGrups(valors) {
  var files = valors.slice(1);              // sense capçalera
  var dosColumnes = valors[0].length >= 2;
  var ordre = [];
  var mapa = {};
  files.forEach(function (f) {
    var nom = dosColumnes ? String(f[0]) : 'Dades';
    var x = dosColumnes ? f[1] : f[0];
    if (typeof x === 'string') x = parseFloat(x.replace(',', '.'));
    if (typeof x !== 'number' || isNaN(x)) return;   // ignora cel·les buides o de text
    if (!(nom in mapa)) { mapa[nom] = []; ordre.push(nom); }
    mapa[nom].push(x);
  });
  return ordre.map(function (nom) { return { nom: nom, valors: mapa[nom] }; });
}

/* ---------- Full i gràfic ---------- */

function creaBoxplot() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var seleccio = ss.getActiveRange();
  if (!seleccio || seleccio.getNumRows() < 2) {
    SpreadsheetApp.getUi().alert('Selecciona primer la taula (capçalera inclosa): una columna de grups i una columna de valors.');
    return;
  }
  var grups = llegeixGrups(seleccio.getValues());
  if (grups.length === 0) {
    SpreadsheetApp.getUi().alert('No he trobat cap valor numèric a la selecció.');
    return;
  }
  var r = calculaBoxplot(grups);

  var nomFull = 'boxplot_calculs';
  var full = ss.getSheetByName(nomFull);
  if (full) { full.clear(); full.getCharts().forEach(function (c) { full.removeChart(c); }); }
  else { full = ss.insertSheet(nomFull); }

  // Taula de càlculs (valors)
  var cap1 = ['Grup', 'n', 'Mínim', 'Q1', 'Mediana', 'Q3', 'Màxim', 'IQR',
              'Límit inferior', 'Límit superior', 'Bigoti inferior', 'Bigoti superior',
              'Atípics baixos', 'Atípics alts'];
  full.getRange(1, 1, 1, cap1.length).setValues([cap1]).setFontWeight('bold');
  // Els noms de grup es guarden com a text (si no, un grup "1950" es llegiria com un número
  // i el gràfic el tractaria com una sèrie en comptes d'una etiqueta).
  full.getRange(2, 1, r.length, 1).setNumberFormat('@');
  var dades = r.map(function (x) {
    return [x.grup, x.n, x.min, x.q1, x.mediana, x.q3, x.max, x.iqr,
            x.limitInf, x.limitSup, x.bigotiInf, x.bigotiSup, x.atipicsBaixos, x.atipicsAlts];
  });
  full.getRange(2, 1, dades.length, cap1.length).setValues(dades);

  // Columnes del gràfic (fórmules: es poden llegir i entendre)
  // P = Q (primera fila de dades = 2). Columnes: A=1 ... N=14; el gràfic comença a la P (16).
  var cap2 = ['Grup', 'Base (invisible)', 'Bigoti inferior', 'Q1 → mediana', 'Mediana → Q3', 'Bigoti superior'];
  full.getRange(1, 16, 1, cap2.length).setValues([cap2]).setFontWeight('bold');
  var formules = [];
  for (var i = 0; i < r.length; i++) {
    var f = i + 2;
    formules.push([
      '=A' + f,
      '=K' + f,            // base: arriba fins al bigoti inferior
      '=D' + f + '-K' + f, // de bigoti inferior a Q1
      '=E' + f + '-D' + f, // de Q1 a mediana
      '=F' + f + '-E' + f, // de mediana a Q3
      '=L' + f + '-F' + f  // de Q3 a bigoti superior
    ]);
  }
  full.getRange(2, 16, formules.length, cap2.length).setFormulas(formules);

  // Mínim de l'eix, una mica per sota del bigoti inferior més baix
  var minEix = Math.floor(Math.min.apply(null, r.map(function (x) { return x.bigotiInf; }))) - 1;

  var grafic = full.newChart()
    .setChartType(Charts.ChartType.COLUMN)
    .addRange(full.getRange(1, 16, r.length + 1, cap2.length))
    .setNumHeaders(1)
    .setPosition(r.length + 4, 1, 0, 0)
    .setOption('title', 'Boxplot per grups')
    .setOption('isStacked', true)
    .setOption('width', 700)
    .setOption('height', 420)
    .setOption('legend', { position: 'bottom' })
    .setOption('vAxis', { viewWindow: { min: minEix } })
    .setOption('series', {
      0: { color: 'transparent', visibleInLegend: false },
      1: { color: '#d9d9d9' },
      2: { color: '#a8c7fa' },
      3: { color: '#4285f4' },
      4: { color: '#d9d9d9' }
    })
    .build();
  full.insertChart(grafic);
  ss.setActiveSheet(full);
}
```
