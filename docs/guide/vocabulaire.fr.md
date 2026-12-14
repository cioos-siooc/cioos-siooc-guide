# Outil de choix de vocabulaire contrôlé

!!! warning "Brouillon — traduction à valider"
    Cette page a été traduite avec l'aide d'un assistant IA et **n'a pas encore été révisée par une personne francophone**. Le contenu technique (termes NVS, codes) est identique à la version anglaise et fiable ; le texte français, lui, devrait être relu avant d'être considéré final. L'outil interactif ci-dessous est pour l'instant **uniquement en anglais** — sa traduction est prévue dans un second temps. Pour signaler une correction : [ouvrez une issue](https://github.com/cioos-siooc/cioos-siooc-guide/issues).

## Pourquoi utiliser un vocabulaire contrôlé?

Comme décrit dans la page [Dictionnaire de variables](dictionnaire.fr.md), attribuer à chaque variable un terme issu d'un vocabulaire contrôlé reconnu — plutôt que (ou en plus d'un) nom propre au projet — est ce qui rend vos données repérables et interopérables avec celles des autres. Le [Plan de gestion de données de CIOOS](../pgd/pgdcioos.fr.md) pose directement la question : *« Vos extrants de recherche contiennent-ils des variables océaniques essentielles (EOV) ou des variables climatiques essentielles (ECV)? »* et *« Si vous utilisez une norme de données ou de métadonnées et/ou des outils pour documenter et décrire vos données, veuillez les énumérer ici. »*

Cette page propose un court outil de décision pour répondre à ces deux questions. Les recommandations proviennent du **[NERC Vocabulary Server (NVS)](https://vocab.nerc.ac.uk/)**, maintenu par le British Oceanographic Data Centre (BODC) — le même système de vocabulaire mentionné dans le modèle de PGD de CIOOS.

Choisissez, dans les trois sections ci-dessous (en anglais pour l'instant), la variable, l'instrument et/ou la plateforme correspondant à votre projet; chaque choix affiche le terme NVS correspondant et un lien vers celui-ci. Ajoutez-en autant que nécessaire, puis copiez le résumé directement dans votre PGD.

!!! note "Ce que fait (et ne fait pas) cet outil"
    Il vous oriente vers **la bonne collection NVS et, lorsqu'il existe, le bon terme général** — il ne tente pas de deviner le code de paramètre exact pour chaque mesure possible (il en existe des milliers, et le bon choix dépend souvent de détails que vous seul connaissez). Pour chaque variable, il pose aussi deux questions complémentaires — **les unités** et **où la mesure est prise** — et vous les redonne comme **termes à essayer vous-même** une fois sur la page de recherche NVS (cette page attend de courts mots-clés, pas une phrase complète, donc le lien lui-même reste une recherche simple par nom de variable). Choisissez-y la meilleure correspondance comme mot final.

<figure style="margin: 1.5rem 0; overflow-x: auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1100 650" role="img" aria-label="The Controlled Vocabulary Finder runs three independent pick-lists — variable, instrument, platform — not one linear path. The variable path has two parallel outcomes: a direct A05 essential-variable term when one exists, and a plain P01/P02 search, with units and measurement context handed back as suggested keywords to try. Instrument and platform resolve directly to L05/L06 terms. All outcomes feed one running summary you copy into your DMP.">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>

  <style>
    text { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; fill: currentColor; }
    .lbl { font-size: 13px; }
    .arrow-lbl { font-size: 10.5px; opacity: .72; }
    .col-head { font-size: 11px; font-weight: 600; letter-spacing: .03em; text-transform: uppercase; opacity: .72; }
    .box { stroke: currentColor; stroke-width: 1.3; }
    .box-direct { fill: color-mix(in srgb, currentColor 7%, transparent); }
    .box-search { fill: color-mix(in srgb, currentColor 7%, transparent); stroke-dasharray: 5 3; }
    .box-start { fill: color-mix(in srgb, currentColor 12%, transparent); stroke: none; }
    .edge { stroke: currentColor; stroke-width: 1.2; fill: none; marker-end: url(#arrow); }
  </style>

  <!-- start -->
  <rect class="box box-start" x="480" y="14" width="260" height="36" rx="18"/>
  <text class="lbl" x="610" y="37" text-anchor="middle">Pick any of the three, in any order</text>

  <!-- fan-out -->
  <path class="edge" d="M 560,50 C 500,70 240,70 150,88"/>
  <path class="edge" d="M 650,50 L 670,88"/>
  <path class="edge" d="M 720,50 C 800,70 940,70 970,88"/>

  <!-- column headers -->
  <text class="col-head" x="150" y="66" text-anchor="middle">Variable</text>
  <text class="col-head" x="670" y="66" text-anchor="middle">Instrument</text>
  <text class="col-head" x="970" y="66" text-anchor="middle">Platform</text>

  <!-- ================= COLUMN A: variable ================= -->
  <rect class="box box-direct" x="40" y="90" width="220" height="42" rx="8"/>
  <text class="lbl" x="150" y="116" text-anchor="middle">Variable category</text>

  <path class="edge" d="M 150,132 L 150,158"/>
  <rect class="box box-direct" x="40" y="158" width="220" height="42" rx="8"/>
  <text class="lbl" x="150" y="184" text-anchor="middle">Pick a variable</text>

  <!-- branch right: A05 direct term -->
  <path class="edge" d="M 260,179 L 300,179"/>
  <rect class="box box-direct" x="300" y="158" width="220" height="42" rx="8"/>
  <text class="lbl" x="410" y="184" text-anchor="middle">A05 term (direct)</text>

  <!-- continue down: units -->
  <path class="edge" d="M 150,200 L 150,226"/>
  <rect class="box box-direct" x="40" y="226" width="220" height="42" rx="8"/>
  <text class="lbl" x="150" y="252" text-anchor="middle">Pick units</text>

  <path class="edge" d="M 150,268 L 150,294"/>
  <rect class="box box-direct" x="40" y="294" width="220" height="42" rx="8"/>
  <text class="lbl" x="150" y="320" text-anchor="middle">Pick context</text>

  <path class="edge" d="M 150,336 L 150,362"/>
  <rect class="box box-search" x="40" y="362" width="220" height="50" rx="8"/>
  <text class="lbl" x="150" y="392" text-anchor="middle">P01/P02 search + hints</text>

  <!-- ================= COLUMN B: instrument ================= -->
  <rect class="box box-direct" x="560" y="90" width="220" height="42" rx="8"/>
  <text class="lbl" x="670" y="116" text-anchor="middle">Instrument category</text>

  <path class="edge" d="M 670,132 L 670,158"/>
  <rect class="box box-direct" x="560" y="158" width="220" height="42" rx="8"/>
  <text class="lbl" x="670" y="184" text-anchor="middle">Pick an instrument</text>

  <path class="edge" d="M 670,200 L 670,226"/>
  <text class="arrow-lbl" x="683" y="217">direct lookup</text>
  <rect class="box box-direct" x="560" y="226" width="220" height="42" rx="8"/>
  <text class="lbl" x="670" y="252" text-anchor="middle">L05 term (direct)</text>

  <!-- ================= COLUMN C: platform ================= -->
  <rect class="box box-direct" x="860" y="90" width="220" height="42" rx="8"/>
  <text class="lbl" x="970" y="116" text-anchor="middle">Platform category</text>

  <path class="edge" d="M 970,132 L 970,158"/>
  <rect class="box box-direct" x="860" y="158" width="220" height="42" rx="8"/>
  <text class="lbl" x="970" y="184" text-anchor="middle">Pick a platform</text>

  <path class="edge" d="M 970,200 L 970,226"/>
  <text class="arrow-lbl" x="983" y="217">direct lookup</text>
  <rect class="box box-direct" x="860" y="226" width="220" height="42" rx="8"/>
  <text class="lbl" x="970" y="252" text-anchor="middle">L06 term (direct)</text>

  <!-- ================= convergence ================= -->
  <path class="edge" d="M 150,412 L 150,440 L 480,440 L 480,470"/>
  <path class="edge" d="M 410,200 L 410,420 L 540,420 L 540,470"/>
  <path class="edge" d="M 670,268 L 670,470"/>
  <path class="edge" d="M 970,268 L 970,440 L 740,440 L 740,470"/>

  <rect class="box box-direct" x="480" y="470" width="260" height="46" rx="8"/>
  <text class="lbl" x="610" y="498" text-anchor="middle">Running summary</text>

  <path class="edge" d="M 610,516 L 610,546"/>
  <rect class="box box-direct" x="520" y="546" width="180" height="42" rx="8"/>
  <text class="lbl" x="610" y="572" text-anchor="middle">Copy to DMP</text>

  <!-- legend -->
  <g transform="translate(40, 612)">
    <rect class="box box-direct" x="0" y="0" width="22" height="16" rx="4"/>
    <text class="arrow-lbl" x="30" y="12">direct NVS term (one click, one verified code)</text>
    <rect class="box box-search" x="400" y="0" width="22" height="16" rx="4"/>
    <text class="arrow-lbl" x="430" y="12">live NVS search, with keyword hints from what you picked</text>
  </g>
</svg>

<figcaption style="font-size: .85rem; opacity: .8; margin-top: .6rem;">L'outil est constitué de trois listes de choix indépendantes, et non d'un seul parcours linéaire. Les cases pleines mènent directement à un terme NVS vérifié; la case en pointillés représente une <em>recherche en direct</em> accompagnée de mots-clés suggérés à partir de vos réponses sur les unités et le contexte, plutôt que de deviner un code P01 potentiellement erroné.</figcaption>
</figure><div class="cv-tool" id="cv-tool">

<style>
.cv-tool {
  --cv-accent: var(--md-primary-fg-color, #52a79b);
  --cv-accent2: var(--md-accent-fg-color, #fa7269);
  margin: 1.5rem 0;
  font-family: inherit;
}
.cv-tool * { box-sizing: border-box; }
.cv-section {
  border: 1px solid var(--md-default-fg-color--lightest, #e0e0e0);
  border-radius: 10px;
  margin-bottom: 1rem;
  overflow: hidden;
  background: var(--md-default-bg-color, #fff);
}
.cv-section__head {
  display: flex;
  align-items: center;
  gap: .6rem;
  padding: .9rem 1.1rem;
  cursor: pointer;
  background: color-mix(in srgb, var(--cv-accent) 10%, transparent);
  user-select: none;
}
.cv-section__head:hover { background: color-mix(in srgb, var(--cv-accent) 16%, transparent); }
.cv-section__head .cv-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.6rem; height: 1.6rem;
  border-radius: 50%;
  background: var(--cv-accent);
  color: #fff;
  font-weight: 700;
  font-size: .85rem;
  flex: none;
}
.cv-section__head h3 { margin: 0; font-size: 1rem; flex: 1; }
.cv-section__head .cv-chevron { transition: transform .2s; font-size: .8rem; opacity: .7; }
.cv-section.is-open .cv-chevron { transform: rotate(90deg); }
.cv-section__body { display: none; padding: 1rem 1.1rem 1.2rem; }
.cv-section.is-open .cv-section__body { display: block; }

.cv-groups, .cv-items { display: flex; flex-wrap: wrap; gap: .5rem; margin: .4rem 0 .8rem; }
.cv-chip {
  border: 1px solid var(--md-default-fg-color--lighter, #ccc);
  background: var(--md-default-bg-color, #fff);
  color: var(--md-default-fg-color, #222);
  border-radius: 999px;
  padding: .35rem .85rem;
  font-size: .85rem;
  cursor: pointer;
  transition: border-color .15s, background .15s;
  line-height: 1.3;
}
.cv-chip:hover { border-color: var(--cv-accent); }
.cv-chip.is-selected {
  background: var(--cv-accent);
  border-color: var(--cv-accent);
  color: #fff;
}
.cv-breadcrumb {
  font-size: .8rem;
  opacity: .75;
  margin-bottom: .5rem;
}
.cv-breadcrumb a { cursor: pointer; text-decoration: underline; }
.cv-text-input {
  display: block;
  width: 100%;
  max-width: 320px;
  border: 1px solid var(--md-default-fg-color--lighter, #ccc);
  background: var(--md-default-bg-color, #fff);
  color: var(--md-default-fg-color, #222);
  border-radius: 6px;
  padding: .4rem .6rem;
  font-size: .85rem;
  margin: .3rem 0 .6rem;
}
.cv-text-input:focus { outline: none; border-color: var(--cv-accent); }

.cv-card {
  border-left: 4px solid var(--cv-accent);
  background: color-mix(in srgb, var(--cv-accent) 7%, var(--md-default-bg-color, #fff));
  border-radius: 6px;
  padding: .8rem 1rem;
  margin: .6rem 0;
  font-size: .9rem;
}
.cv-card h4 { margin: 0 0 .4rem; font-size: .95rem; }
.cv-card p { margin: .3rem 0; }
.cv-card .cv-flag {
  display: inline-block;
  font-size: .72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .03em;
  padding: .1rem .45rem;
  border-radius: 4px;
  background: var(--cv-accent2);
  color: #fff;
  margin-left: .4rem;
}
.cv-card .cv-add {
  margin-top: .5rem;
  border: none;
  background: var(--cv-accent);
  color: #fff;
  border-radius: 6px;
  padding: .4rem .9rem;
  font-size: .82rem;
  cursor: pointer;
  font-weight: 600;
}
.cv-card .cv-add:hover { filter: brightness(1.08); }
.cv-card .cv-add:disabled { opacity: .55; cursor: default; }

.cv-summary {
  border: 2px solid var(--cv-accent);
  border-radius: 10px;
  padding: 1rem 1.1rem;
  background: var(--md-default-bg-color, #fff);
}
.cv-summary h3 { margin-top: 0; }
.cv-summary__empty { opacity: .65; font-size: .9rem; }
.cv-summary ul { margin: .4rem 0; padding-left: 1.2rem; }
.cv-summary li { margin-bottom: .6rem; font-size: .88rem; }
.cv-summary li .cv-remove {
  margin-left: .4rem;
  color: var(--cv-accent2);
  cursor: pointer;
  font-size: .8rem;
  text-decoration: underline;
}
.cv-copy-btn {
  margin-top: .8rem;
  border: 1px solid var(--cv-accent);
  background: transparent;
  color: var(--cv-accent);
  border-radius: 6px;
  padding: .45rem 1rem;
  font-size: .85rem;
  cursor: pointer;
  font-weight: 600;
}
.cv-copy-btn:hover { background: var(--cv-accent); color: #fff; }
.cv-copy-status { font-size: .8rem; margin-left: .6rem; opacity: .8; }
</style>

<div class="cv-section is-open" data-step="eov">
  <div class="cv-section__head" onclick="cvToggle(this)">
    <span class="cv-num">1</span>
    <h3>What variable are you measuring? <small>(Essential Ocean/Climate Variable)</small></h3>
    <span class="cv-chevron">&#9656;</span>
  </div>
  <div class="cv-section__body" data-body="eov"></div>
</div>

<div class="cv-section" data-step="instrument">
  <div class="cv-section__head" onclick="cvToggle(this)">
    <span class="cv-num">2</span>
    <h3>What instrument will you use?</h3>
    <span class="cv-chevron">&#9656;</span>
  </div>
  <div class="cv-section__body" data-body="instrument"></div>
</div>

<div class="cv-section" data-step="platform">
  <div class="cv-section__head" onclick="cvToggle(this)">
    <span class="cv-num">3</span>
    <h3>What platform will host the measurement?</h3>
    <span class="cv-chevron">&#9656;</span>
  </div>
  <div class="cv-section__body" data-body="platform"></div>
</div>

<div class="cv-summary">
  <h3>Your recommended vocabulary terms</h3>
  <div id="cv-summary-content"><p class="cv-summary__empty">Nothing selected yet &mdash; make a choice above and click &ldquo;Add to my list&rdquo; to build your summary.</p></div>
  <button class="cv-copy-btn" onclick="cvCopySummary()">Copy summary for my DMP</button>
  <span class="cv-copy-status" id="cv-copy-status"></span>
</div>

</div>

<script>
(function () {
  var CV_DATA = {"eovs":{"Physics":[{"name":"Sea state","approx":true,"dwc":false,"a05":{"collection":"A05","code":"EV_WAVES","label":"Waves","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_WAVES/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+state","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+state","unit_groups":["Pressure / depth","Time"]},{"name":"Ocean surface stress","approx":false,"dwc":false,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Ocean+surface+stress","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Ocean+surface+stress","unit_groups":["Force / stress"]},{"name":"Sea ice","approx":false,"dwc":false,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+ice","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+ice","unit_groups":["Percent / dimensionless","Pressure / depth"]},{"name":"Sea surface height","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_SEALVL","label":"Sea Level","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_SEALVL/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+surface+height","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+surface+height","unit_groups":["Pressure / depth"]},{"name":"Sea surface temperature","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_SEATEMP","label":"Temperature","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_SEATEMP/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+surface+temperature","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+surface+temperature","unit_groups":["Temperature"]},{"name":"Subsurface temperature","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_SEATEMP","label":"Temperature","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_SEATEMP/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Subsurface+temperature","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Subsurface+temperature","unit_groups":["Temperature"]},{"name":"Surface currents","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_CURR","label":"Currents","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_CURR/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Surface+currents","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Surface+currents","unit_groups":["Speed / velocity","Angle / direction"]},{"name":"Subsurface currents","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_CURR","label":"Currents","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_CURR/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Subsurface+currents","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Subsurface+currents","unit_groups":["Speed / velocity","Angle / direction"]},{"name":"Sea surface salinity","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_SALIN","label":"Salinity","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_SALIN/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+surface+salinity","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+surface+salinity","unit_groups":["Salinity"]},{"name":"Subsurface salinity","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_SALIN","label":"Salinity","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_SALIN/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Subsurface+salinity","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Subsurface+salinity","unit_groups":["Salinity"]},{"name":"Ocean surface heat flux","approx":true,"dwc":false,"a05":{"collection":"A05","code":"EV_RADFLX","label":"Radiative fluxes","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_RADFLX/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Ocean+surface+heat+flux","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Ocean+surface+heat+flux","unit_groups":["Radiative / heat flux"]},{"name":"Ocean bottom pressure","approx":false,"dwc":false,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Ocean+bottom+pressure","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Ocean+bottom+pressure","unit_groups":["Pressure / depth"]},{"name":"Turbulent diapycnal fluxes (pilot)","approx":false,"dwc":false,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Turbulent+diapycnal+fluxes+(pilot)","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Turbulent+diapycnal+fluxes+(pilot)","unit_groups":["Turbulence / variance"]}],"Biogeochemistry":[{"name":"Oxygen","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_OXY","label":"Oxygen","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_OXY/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Oxygen","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Oxygen","unit_groups":["Concentration (dissolved gas/nutrient)","Percent / dimensionless"]},{"name":"Nutrients","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_NUTS","label":"Nutrients","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_NUTS/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Nutrients","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Nutrients","unit_groups":["Concentration (dissolved gas/nutrient)"]},{"name":"Inorganic carbon","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_CO2","label":"Carbonate system","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_CO2/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Inorganic+carbon","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Inorganic+carbon","unit_groups":["Concentration (dissolved gas/nutrient)","Partial pressure","pH"]},{"name":"Transient tracers","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_TTRACE","label":"Transient tracers","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_TTRACE/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Transient+tracers","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Transient+tracers","unit_groups":["Concentration (dissolved gas/nutrient)"]},{"name":"Particulate matter","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_POM","label":"Suspended particulates","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_POM/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Particulate+matter","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Particulate+matter","unit_groups":["Concentration (mass/volume)"]},{"name":"Nitrous oxide","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_N2O","label":"Nitrous oxide","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_N2O/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Nitrous+oxide","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Nitrous+oxide","unit_groups":["Concentration (dissolved gas/nutrient)"]},{"name":"Stable carbon isotopes","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_13C","label":"Carbon isotope 13C","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_13C/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Stable+carbon+isotopes","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Stable+carbon+isotopes","unit_groups":[]},{"name":"Dissolved organic carbon","approx":true,"dwc":false,"a05":{"collection":"A05","code":"EV_DOM","label":"Dissolved organic matter","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_DOM/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Dissolved+organic+carbon","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Dissolved+organic+carbon","unit_groups":["Concentration (dissolved gas/nutrient)","Concentration (mass/volume)"]}],"Biology and Ecosystems":[{"name":"Phytoplankton biomass and diversity","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_PHYT","label":"Phytoplankton biomass and diversity","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_PHYT/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Phytoplankton+biomass+and+diversity","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Phytoplankton+biomass+and+diversity","unit_groups":["Concentration (mass/volume)","Count"]},{"name":"Zooplankton biomass and diversity","approx":false,"dwc":false,"a05":{"collection":"A05","code":"EV_ZOO","label":"Zooplankton biomass and diversity","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_ZOO/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Zooplankton+biomass+and+diversity","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Zooplankton+biomass+and+diversity","unit_groups":["Concentration (mass/volume)","Count"]},{"name":"Fish abundance and distribution","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Fish+abundance+and+distribution","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Fish+abundance+and+distribution","unit_groups":["Count"]},{"name":"Sea turtles abundance and distribution","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Sea+turtles+abundance+and+distribution","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Sea+turtles+abundance+and+distribution","unit_groups":["Count"]},{"name":"Seabirds abundance and distribution","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Seabirds+abundance+and+distribution","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Seabirds+abundance+and+distribution","unit_groups":["Count"]},{"name":"Marine mammal abundance and distribution","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Marine+mammal+abundance+and+distribution","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Marine+mammal+abundance+and+distribution","unit_groups":["Count"]},{"name":"Coral cover and composition","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Coral+cover+and+composition","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Coral+cover+and+composition","unit_groups":["Percent / dimensionless"]},{"name":"Seagrass cover and composition","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Seagrass+cover+and+composition","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Seagrass+cover+and+composition","unit_groups":["Percent / dimensionless"]},{"name":"Macroalgal canopy cover and composition","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Macroalgal+canopy+cover+and+composition","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Macroalgal+canopy+cover+and+composition","unit_groups":["Percent / dimensionless"]},{"name":"Mangrove cover and composition","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Mangrove+cover+and+composition","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Mangrove+cover+and+composition","unit_groups":["Percent / dimensionless"]},{"name":"Microbe biomass and diversity (pilot)","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Microbe+biomass+and+diversity+(pilot)","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Microbe+biomass+and+diversity+(pilot)","unit_groups":["Concentration (mass/volume)","Count"]},{"name":"Benthic invertebrate abundance and distribution (pilot)","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Benthic+invertebrate+abundance+and+distribution+(pilot)","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Benthic+invertebrate+abundance+and+distribution+(pilot)","unit_groups":["Count","Areal mass"]}],"Cross-Disciplinary":[{"name":"Ocean sound","approx":false,"dwc":false,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Ocean+sound","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Ocean+sound","unit_groups":["Sound level"]},{"name":"Ocean colour","approx":true,"dwc":false,"a05":{"collection":"A05","code":"EV_CHLA","label":"Chlorophyll-a and fluorescence","url":"https://vocab.nerc.ac.uk/collection/A05/current/EV_CHLA/"},"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Ocean+colour","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Ocean+colour","unit_groups":["Concentration (mass/volume)"]},{"name":"Marine debris (pilot)","approx":false,"dwc":true,"a05":null,"p01_search":"https://vocab.nerc.ac.uk/search_nvs/P01/?searchstr=Marine+debris+(pilot)","p02_search":"https://vocab.nerc.ac.uk/search_nvs/P02/?searchstr=Marine+debris+(pilot)","unit_groups":["Count","Areal mass"]}]},"instruments":{"Water column physical/chemical sensors":[{"collection":"L05","code":"130","label":"CTD","url":"https://vocab.nerc.ac.uk/collection/L05/current/130/"},{"collection":"L05","code":"131","label":"CTD undulators","url":"https://vocab.nerc.ac.uk/collection/L05/current/131/"},{"collection":"L05","code":"133","label":"Thermosalinographs","url":"https://vocab.nerc.ac.uk/collection/L05/current/133/"},{"collection":"L05","code":"134","label":"Water temperature sensor","url":"https://vocab.nerc.ac.uk/collection/L05/current/134/"},{"collection":"L05","code":"350","label":"Salinity sensor","url":"https://vocab.nerc.ac.uk/collection/L05/current/350/"},{"collection":"L05","code":"351","label":"Dissolved gas sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/351/"},{"collection":"L05","code":"355","label":"pH sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/355/"},{"collection":"L05","code":"185","label":"Sound velocity sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/185/"},{"collection":"L05","code":"184","label":"Microstructure sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/184/"},{"collection":"L05","code":"389","label":"Expendable bathythermographs","url":"https://vocab.nerc.ac.uk/collection/L05/current/389/"},{"collection":"L05","code":"132","label":"Bathythermographs","url":"https://vocab.nerc.ac.uk/collection/L05/current/132/"},{"collection":"L05","code":"354","label":"Expendable CTDs","url":"https://vocab.nerc.ac.uk/collection/L05/current/354/"}],"Currents & waves":[{"collection":"L05","code":"114","label":"Current meters","url":"https://vocab.nerc.ac.uk/collection/L05/current/114/"},{"collection":"L05","code":"115","label":"Current profilers","url":"https://vocab.nerc.ac.uk/collection/L05/current/115/"},{"collection":"L05","code":"116","label":"Lowered current profilers","url":"https://vocab.nerc.ac.uk/collection/L05/current/116/"},{"collection":"L05","code":"384","label":"ADVs and turbulence probes","url":"https://vocab.nerc.ac.uk/collection/L05/current/384/"},{"collection":"L05","code":"110","label":"Wave recorders","url":"https://vocab.nerc.ac.uk/collection/L05/current/110/"},{"collection":"L05","code":"111","label":"Sea level recorders","url":"https://vocab.nerc.ac.uk/collection/L05/current/111/"}],"Optical / bio-optical sensors":[{"collection":"L05","code":"113","label":"Fluorometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/113/"},{"collection":"L05","code":"353","label":"Active fluorometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/353/"},{"collection":"L05","code":"123","label":"Optical backscatter sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/123/"},{"collection":"L05","code":"122","label":"Radiometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/122/"},{"collection":"L05","code":"304","label":"Ocean colour radiometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/304/"},{"collection":"L05","code":"183","label":"Acoustic backscatter sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/183/"}],"Nutrient & carbon chemistry":[{"collection":"L05","code":"181","label":"Nutrient analysers","url":"https://vocab.nerc.ac.uk/collection/L05/current/181/"},{"collection":"L05","code":"86","label":"Inorganic carbon analysers","url":"https://vocab.nerc.ac.uk/collection/L05/current/86/"},{"collection":"L05","code":"356","label":"Redox potential sensors","url":"https://vocab.nerc.ac.uk/collection/L05/current/356/"}],"Water & particle sampling":[{"collection":"L05","code":"30","label":"Discrete water samplers","url":"https://vocab.nerc.ac.uk/collection/L05/current/30/"},{"collection":"L05","code":"31","label":"Continuous water samplers","url":"https://vocab.nerc.ac.uk/collection/L05/current/31/"},{"collection":"L05","code":"33","label":"Sediment traps","url":"https://vocab.nerc.ac.uk/collection/L05/current/33/"},{"collection":"L05","code":"32","label":"Particulates samplers","url":"https://vocab.nerc.ac.uk/collection/L05/current/32/"}],"Plankton & biology sampling":[{"collection":"L05","code":"22","label":"Plankton nets","url":"https://vocab.nerc.ac.uk/collection/L05/current/22/"},{"collection":"L05","code":"21","label":"Plankton recorders","url":"https://vocab.nerc.ac.uk/collection/L05/current/21/"},{"collection":"L05","code":"68","label":"Multinets","url":"https://vocab.nerc.ac.uk/collection/L05/current/68/"},{"collection":"L05","code":"69","label":"Neuston nets","url":"https://vocab.nerc.ac.uk/collection/L05/current/69/"},{"collection":"L05","code":"352","label":"Plankton categorisers and counters","url":"https://vocab.nerc.ac.uk/collection/L05/current/352/"}],"Acoustic / sonar":[{"collection":"L05","code":"157","label":"Multi-beam echosounders","url":"https://vocab.nerc.ac.uk/collection/L05/current/157/"},{"collection":"L05","code":"156","label":"Single-beam echosounders","url":"https://vocab.nerc.ac.uk/collection/L05/current/156/"},{"collection":"L05","code":"152","label":"Sidescan sonars","url":"https://vocab.nerc.ac.uk/collection/L05/current/152/"},{"collection":"L05","code":"369","label":"Hydrophones","url":"https://vocab.nerc.ac.uk/collection/L05/current/369/"},{"collection":"L05","code":"112","label":"Inverted echosounders","url":"https://vocab.nerc.ac.uk/collection/L05/current/112/"}],"Meteorological / surface flux":[{"collection":"L05","code":"101","label":"Anemometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/101/"},{"collection":"L05","code":"102","label":"Meteorological packages","url":"https://vocab.nerc.ac.uk/collection/L05/current/102/"},{"collection":"L05","code":"308","label":"Atmospheric radiometers","url":"https://vocab.nerc.ac.uk/collection/L05/current/308/"},{"collection":"L05","code":"381","label":"Precipitation gauges","url":"https://vocab.nerc.ac.uk/collection/L05/current/381/"}],"Sediment & geological sampling":[{"collection":"L05","code":"50","label":"Sediment grabs","url":"https://vocab.nerc.ac.uk/collection/L05/current/50/"},{"collection":"L05","code":"51","label":"Unconsolidated sediment corers","url":"https://vocab.nerc.ac.uk/collection/L05/current/51/"},{"collection":"L05","code":"60","label":"Sediment dredges","url":"https://vocab.nerc.ac.uk/collection/L05/current/60/"}],"Other / not listed":[{"collection":"L05","code":"","label":"Browse the full L05 collection","url":"https://vocab.nerc.ac.uk/collection/L05/current/","note":"Not seeing your instrument? The SeaVoX Device Catalogue (L22) goes to exact manufacturer/model level too."}]},"platforms":{"Research vessel / ship":[{"collection":"L06","code":"31","label":"research vessel","url":"https://vocab.nerc.ac.uk/collection/L06/current/31/"},{"collection":"L06","code":"32","label":"vessel of opportunity","url":"https://vocab.nerc.ac.uk/collection/L06/current/32/"},{"collection":"L06","code":"36","label":"fishing vessel","url":"https://vocab.nerc.ac.uk/collection/L06/current/36/"},{"collection":"L06","code":"33","label":"self-propelled small boat","url":"https://vocab.nerc.ac.uk/collection/L06/current/33/"},{"collection":"L06","code":"37","label":"self-propelled boat","url":"https://vocab.nerc.ac.uk/collection/L06/current/37/"},{"collection":"L06","code":"38","label":"man-powered boat","url":"https://vocab.nerc.ac.uk/collection/L06/current/38/"}],"Moored buoy / mooring":[{"collection":"L06","code":"41","label":"moored surface buoy","url":"https://vocab.nerc.ac.uk/collection/L06/current/41/"},{"collection":"L06","code":"43","label":"subsurface mooring","url":"https://vocab.nerc.ac.uk/collection/L06/current/43/"},{"collection":"L06","code":"48","label":"mooring","url":"https://vocab.nerc.ac.uk/collection/L06/current/48/"},{"collection":"L06","code":"49","label":"surface ice buoy","url":"https://vocab.nerc.ac.uk/collection/L06/current/49/"}],"Drifting buoy / float":[{"collection":"L06","code":"42","label":"drifting surface float","url":"https://vocab.nerc.ac.uk/collection/L06/current/42/"},{"collection":"L06","code":"44","label":"drifting subsurface float","url":"https://vocab.nerc.ac.uk/collection/L06/current/44/"},{"collection":"L06","code":"46","label":"drifting subsurface profiling float","url":"https://vocab.nerc.ac.uk/collection/L06/current/46/"},{"collection":"L06","code":"47","label":"float","url":"https://vocab.nerc.ac.uk/collection/L06/current/47/"}],"Profiler / glider":[{"collection":"L06","code":"45","label":"fixed subsurface vertical profiler","url":"https://vocab.nerc.ac.uk/collection/L06/current/45/"},{"collection":"L06","code":"27","label":"sub-surface gliders","url":"https://vocab.nerc.ac.uk/collection/L06/current/27/"},{"collection":"L06","code":"3C","label":"surface gliders","url":"https://vocab.nerc.ac.uk/collection/L06/current/3C/"},{"collection":"L06","code":"6A","label":"glider","url":"https://vocab.nerc.ac.uk/collection/L06/current/6A/"},{"collection":"L06","code":"4A","label":"ice-tethered subsurface profiling float","url":"https://vocab.nerc.ac.uk/collection/L06/current/4A/"}],"AUV / submersible":[{"collection":"L06","code":"25","label":"autonomous underwater vehicle","url":"https://vocab.nerc.ac.uk/collection/L06/current/25/"},{"collection":"L06","code":"22","label":"propelled unmanned submersible","url":"https://vocab.nerc.ac.uk/collection/L06/current/22/"},{"collection":"L06","code":"23","label":"towed unmanned submersible","url":"https://vocab.nerc.ac.uk/collection/L06/current/23/"},{"collection":"L06","code":"26","label":"lowered unmanned submersible","url":"https://vocab.nerc.ac.uk/collection/L06/current/26/"},{"collection":"L06","code":"3B","label":"autonomous surface water vehicle","url":"https://vocab.nerc.ac.uk/collection/L06/current/3B/"}],"Fixed / land / seafloor station":[{"collection":"L06","code":"10","label":"land or seafloor","url":"https://vocab.nerc.ac.uk/collection/L06/current/10/"},{"collection":"L06","code":"11","label":"fixed benthic node","url":"https://vocab.nerc.ac.uk/collection/L06/current/11/"},{"collection":"L06","code":"16","label":"offshore structure","url":"https://vocab.nerc.ac.uk/collection/L06/current/16/"},{"collection":"L06","code":"17","label":"coastal structure","url":"https://vocab.nerc.ac.uk/collection/L06/current/17/"},{"collection":"L06","code":"14","label":"land/onshore structure","url":"https://vocab.nerc.ac.uk/collection/L06/current/14/"},{"collection":"L06","code":"18","label":"river station","url":"https://vocab.nerc.ac.uk/collection/L06/current/18/"}],"Satellite / remote sensing":[{"collection":"L06","code":"64","label":"geostationary orbiting satellite","url":"https://vocab.nerc.ac.uk/collection/L06/current/64/"},{"collection":"L06","code":"65","label":"orbiting satellite","url":"https://vocab.nerc.ac.uk/collection/L06/current/65/"},{"collection":"L06","code":"68","label":"satellite","url":"https://vocab.nerc.ac.uk/collection/L06/current/68/"}],"Aircraft / UAV":[{"collection":"L06","code":"62","label":"aeroplane","url":"https://vocab.nerc.ac.uk/collection/L06/current/62/"},{"collection":"L06","code":"67","label":"helicopter","url":"https://vocab.nerc.ac.uk/collection/L06/current/67/"},{"collection":"L06","code":"6D","label":"unmanned aerial vehicle","url":"https://vocab.nerc.ac.uk/collection/L06/current/6D/"},{"collection":"L06","code":"61","label":"research aeroplane","url":"https://vocab.nerc.ac.uk/collection/L06/current/61/"}],"Animal-borne":[{"collection":"L06","code":"75","label":"cetacean","url":"https://vocab.nerc.ac.uk/collection/L06/current/75/"},{"collection":"L06","code":"76","label":"fish","url":"https://vocab.nerc.ac.uk/collection/L06/current/76/"},{"collection":"L06","code":"74","label":"seabird and duck","url":"https://vocab.nerc.ac.uk/collection/L06/current/74/"},{"collection":"L06","code":"77","label":"land-sea mammals","url":"https://vocab.nerc.ac.uk/collection/L06/current/77/"},{"collection":"L06","code":"73","label":"flightless bird","url":"https://vocab.nerc.ac.uk/collection/L06/current/73/"}],"Ice-based":[{"collection":"L06","code":"91","label":"ice island","url":"https://vocab.nerc.ac.uk/collection/L06/current/91/"},{"collection":"L06","code":"93","label":"pack ice","url":"https://vocab.nerc.ac.uk/collection/L06/current/93/"},{"collection":"L06","code":"94","label":"drift ice","url":"https://vocab.nerc.ac.uk/collection/L06/current/94/"}],"Other / not listed":[{"collection":"L06","code":"","label":"Browse the full L06 collection","url":"https://vocab.nerc.ac.uk/collection/L06/current/","note":"Not seeing your platform? Browse the full list below."}]},"units":{"Temperature":[{"collection":"P06","code":"UPAA","label":"degrees Celsius","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPAA/"}],"Salinity":[{"collection":"P06","code":"PSUX","label":"practical salinity units","url":"https://vocab.nerc.ac.uk/collection/P06/current/PSUX/"},{"collection":"P06","code":"UPPT","label":"parts per thousand","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPPT/"},{"collection":"P06","code":"UGKG","label":"grams per kilogram","url":"https://vocab.nerc.ac.uk/collection/P06/current/UGKG/"}],"Concentration (dissolved gas/nutrient)":[{"collection":"P06","code":"KGUM","label":"micromoles per kilogram","url":"https://vocab.nerc.ac.uk/collection/P06/current/KGUM/"},{"collection":"P06","code":"UPOX","label":"micromoles per litre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPOX/"},{"collection":"P06","code":"UPNM","label":"nanomoles per litre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPNM/"},{"collection":"P06","code":"UMGL","label":"milligrams per litre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UMGL/"},{"collection":"P06","code":"UMLL","label":"millilitres per litre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UMLL/"}],"Concentration (mass/volume)":[{"collection":"P06","code":"UMMC","label":"milligrams per cubic metre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UMMC/"},{"collection":"P06","code":"UGPL","label":"micrograms per litre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UGPL/"}],"Pressure / depth":[{"collection":"P06","code":"UPDB","label":"decibars","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPDB/"},{"collection":"P06","code":"ULAA","label":"metres","url":"https://vocab.nerc.ac.uk/collection/P06/current/ULAA/"}],"Speed / velocity":[{"collection":"P06","code":"UVAA","label":"metres per second","url":"https://vocab.nerc.ac.uk/collection/P06/current/UVAA/"},{"collection":"P06","code":"UVBB","label":"centimetres per second","url":"https://vocab.nerc.ac.uk/collection/P06/current/UVBB/"}],"Partial pressure":[{"collection":"P06","code":"UATM","label":"microatmospheres","url":"https://vocab.nerc.ac.uk/collection/P06/current/UATM/"}],"Percent / dimensionless":[{"collection":"P06","code":"UPCT","label":"percent","url":"https://vocab.nerc.ac.uk/collection/P06/current/UPCT/"}],"Angle / direction":[{"collection":"P06","code":"UAAA","label":"degrees","url":"https://vocab.nerc.ac.uk/collection/P06/current/UAAA/"}],"Radiative / heat flux":[{"collection":"P06","code":"UFAA","label":"watts per square metre","url":"https://vocab.nerc.ac.uk/collection/P06/current/UFAA/"}],"Areal mass":[{"collection":"P06","code":"KMP2","label":"kilograms per square metre","url":"https://vocab.nerc.ac.uk/collection/P06/current/KMP2/"}],"Turbulence / variance":[{"collection":"P06","code":"SQM2","label":"square metres per second squared","url":"https://vocab.nerc.ac.uk/collection/P06/current/SQM2/"}],"pH":[{"collection":"P06","code":"UUPH","label":"pH units","url":"https://vocab.nerc.ac.uk/collection/P06/current/UUPH/"}],"Force / stress":[{"collection":"P06","code":"PASX","label":"pascals","url":"https://vocab.nerc.ac.uk/collection/P06/current/PASX/"}],"Sound level":[{"collection":"P06","code":"UDBL","label":"decibels","url":"https://vocab.nerc.ac.uk/collection/P06/current/UDBL/"}],"Time":[{"collection":"P06","code":"UTBB","label":"seconds","url":"https://vocab.nerc.ac.uk/collection/P06/current/UTBB/"}],"Count":[{"collection":"P06","code":"UCNT","label":"counts","url":"https://vocab.nerc.ac.uk/collection/P06/current/UCNT/"}],"Other / not listed":[{"collection":"P06","code":"","label":"Browse the full P06 collection","url":"https://vocab.nerc.ac.uk/collection/P06/current/","note":"Not seeing your unit? Browse the full list below."}]},"contexts":[{"label":"in the water column","keyword":"water"},{"label":"at the sea surface","keyword":"surface"},{"label":"at the sea floor / in sediment","keyword":"sediment"},{"label":"in the atmosphere","keyword":"atmosphere"},{"label":"in ice","keyword":"ice"},{"label":"in a biological sample","keyword":"biota"},{"label":"in seawater (unspecified depth)","keyword":"seawater"},{"label":"other / not listed","keyword":""}]};

  var state = { eov: [], instrument: [], platform: [] };

  function el(tag, attrs, children) {
    var e = document.createElement(tag);
    attrs = attrs || {};
    for (var k in attrs) {
      if (k === "class") e.className = attrs[k];
      else if (k === "html") e.innerHTML = attrs[k];
      else if (k === "onclick") e.addEventListener("click", attrs[k]);
      else e.setAttribute(k, attrs[k]);
    }
    (children || []).forEach(function (c) { if (c) e.appendChild(c); });
    return e;
  }

  window.cvToggle = function (headEl) {
    var section = headEl.closest(".cv-section");
    var wasOpen = section.classList.contains("is-open");
    document.querySelectorAll(".cv-tool .cv-section").forEach(function (s) {
      s.classList.remove("is-open");
    });
    if (!wasOpen) section.classList.add("is-open");
  };

  function termLine(t, labelPrefix) {
    return labelPrefix + " <strong>" + t.collection + ": " + t.label +
      "</strong> &mdash; <a href=\"" + t.url + "\" target=\"_blank\" rel=\"noopener\">view term on NVS</a>";
  }

  // ---- EOV step --------------------------------------------------------
  function renderEovGroups(container) {
    container.innerHTML = "";
    container.appendChild(el("p", { html:
      "GOOS Essential Ocean Variables and GCOS Essential Climate Variables overlap heavily " +
      "(both describe the same physical/biogeochemical ocean, just framed for observing-system vs. " +
      "climate-monitoring purposes) &mdash; pick the closest match below for either." }));
    var groups = el("div", { class: "cv-groups" });
    Object.keys(CV_DATA.eovs).forEach(function (g) {
      groups.appendChild(el("button", {
        class: "cv-chip", onclick: function () { renderEovItems(container, g); }
      }, [document.createTextNode(g)]));
    });
    groups.appendChild(el("button", {
      class: "cv-chip", onclick: function () { renderEovOther(container); }
    }, [document.createTextNode("Other / not listed")]));
    container.appendChild(groups);
  }

  function renderEovOther(container) {
    container.innerHTML = "";
    var crumb = el("div", { class: "cv-breadcrumb" });
    crumb.appendChild(el("a", { onclick: function () { renderEovGroups(container); } }, [document.createTextNode("← variable categories")]));
    crumb.appendChild(document.createTextNode(" / Other / not listed"));
    container.appendChild(crumb);

    var box = el("div", { class: "cv-card" });
    box.appendChild(el("p", { html:
      "Not one of the listed EOVs/ECVs? Type the parameter name you're measuring " +
      "&mdash; you'll still get a live P01/P02 search and a context picker, just without a " +
      "curated essential-variable anchor or a pre-filtered unit list." }));
    var input = el("input", { type: "text", placeholder: "e.g. dissolved methane", class: "cv-text-input" });
    box.appendChild(input);
    var goBtn = el("button", { class: "cv-chip" }, [document.createTextNode("Use this")]);
    goBtn.addEventListener("click", function () {
      var name = input.value.trim();
      if (!name) { input.focus(); return; }
      renderEovCard(container, "Other / not listed", { name: name, approx: false, dwc: false, a05: null, unit_groups: [] });
    });
    box.appendChild(goBtn);
    container.appendChild(box);
  }

  function renderEovItems(container, group) {
    container.innerHTML = "";
    var crumb = el("div", { class: "cv-breadcrumb" });
    var back = el("a", { onclick: function () { renderEovGroups(container); } }, [document.createTextNode("← variable categories")]);
    crumb.appendChild(back);
    crumb.appendChild(document.createTextNode(" / " + group));
    container.appendChild(crumb);

    var items = el("div", { class: "cv-items" });
    CV_DATA.eovs[group].forEach(function (v) {
      items.appendChild(el("button", {
        class: "cv-chip", onclick: function () { renderEovCard(container, group, v); }
      }, [document.createTextNode(v.name)]));
    });
    container.appendChild(items);
  }

  function buildSearchUrl(collection, variableName) {
    // Deliberately bare: the NVS search tool's own placeholder documents "%"
    // as its term separator (e.g. "chlorophyll%sediment"), not a natural-
    // language phrase with stopwords -- and P01 labels don't contain unit
    // text at all (units are a separate P06 relationship), so stuffing
    // units into this query never helped match anyway. A long guessed query
    // risks an error page on a tool whose exact grammar isn't documented
    // beyond that one example; a clean variable-name search reliably works.
    return "https://vocab.nerc.ac.uk/search_nvs/" + collection + "/?searchstr=" +
      encodeURIComponent(variableName).replace(/%20/g, "+");
  }

  function renderEovCard(container, group, v) {
    if (CV_DATA.eovs[group]) { renderEovItems(container, group); } else { renderEovOther(container); }
    var pending = { unit: null, unitLabel: null, ctx: null, ctxKeyword: null };

    var card = el("div", { class: "cv-card" });
    var h4 = el("h4", {}, [document.createTextNode(v.name)]);
    if (v.approx) h4.appendChild(el("span", { class: "cv-flag", html: "related, not exact" }));
    card.appendChild(h4);

    if (v.dwc) {
      card.appendChild(el("p", { html:
        "This is biology/occurrence data, not a physical parameter &mdash; <strong>Darwin Core</strong> and " +
        "<strong>OBIS</strong> are the right fit here, not an NVS parameter term. See the " +
        "<a href=\"../dictionnaire/\">Variable Dictionary</a> page for Darwin Core guidance, and " +
        "<a href=\"https://obis.org/\" target=\"_blank\" rel=\"noopener\">obis.org</a>." }));
    } else if (v.a05) {
      card.appendChild(el("p", { html: termLine(v.a05, "Essential-variable anchor:") }));
    } else {
      card.appendChild(el("p", { html:
        "No AtlantOS essential-variable term (NVS A05) covers this one directly &mdash; go straight to the precise parameter search below." }));
    }

    var linksP = el("p");
    var hintP = el("p");
    var refineBox = el("div");

    function redraw() {
      linksP.innerHTML =
        "Precise parameter: <a href=\"" + buildSearchUrl("P01", v.name) +
        "\" target=\"_blank\" rel=\"noopener\">search NVS P01 (BODC Parameter Usage Vocabulary)</a>" +
        " &middot; Discovery/metadata-level: <a href=\"" + buildSearchUrl("P02", v.name) +
        "\" target=\"_blank\" rel=\"noopener\">search NVS P02</a>";
      var hints = [];
      if (pending.ctxKeyword) hints.push(pending.ctxKeyword);
      if (pending.unitLabel) hints.push(pending.unitLabel);
      hintP.innerHTML = hints.length
        ? "If the results aren't specific enough, try narrowing that search box yourself with: <strong>" + hints.join("</strong>, <strong>") + "</strong>."
        : "";
    }

    if (!v.dwc) {
      refineBox.appendChild(el("p", { html: "<strong>Narrow it down</strong> (optional, but helps you pick the right result once you're on the search page):" }));

      // -- units --
      // Narrowed to this variable's own unit_groups (e.g. subsurface salinity
      // only offers psu/ppt/g per kg) rather than every unit NVS knows about,
      // since showing (say) decibels as a salinity unit is actively misleading.
      // Falls back to the full list for a variable with no curated mapping
      // (the free-text "Other" path, or "Stable carbon isotopes" -- no
      // verified P06 code for permil exists in this dataset).
      refineBox.appendChild(el("p", { html: "What units will you report this in?" }));
      var unitKeys = (v.unit_groups && v.unit_groups.length)
        ? v.unit_groups.filter(function (k) { return CV_DATA.units.hasOwnProperty(k); })
        : Object.keys(CV_DATA.units).filter(function (k) { return k !== "Other / not listed"; });
      if (unitKeys.indexOf("Other / not listed") === -1) unitKeys.push("Other / not listed");
      var unitGroups = el("div", { class: "cv-groups" });
      unitKeys.forEach(function (ug) {
        unitGroups.appendChild(el("button", {
          class: "cv-chip", onclick: function () { showUnitItems(ug); }
        }, [document.createTextNode(ug)]));
      });
      var unitItemsBox = el("div");
      refineBox.appendChild(unitGroups);
      refineBox.appendChild(unitItemsBox);

      function showUnitItems(ug) {
        unitItemsBox.innerHTML = "";
        if (ug === "Other / not listed") {
          var browse = CV_DATA.units[ug][0];
          unitItemsBox.appendChild(el("p", { html:
            (browse.note ? browse.note + " " : "") +
            "<a href=\"" + browse.url + "\" target=\"_blank\" rel=\"noopener\">" + browse.label + "</a>." }));
          return;
        }
        var items = el("div", { class: "cv-items" });
        CV_DATA.units[ug].forEach(function (u) {
          var chip = el("button", { class: "cv-chip" }, [document.createTextNode(u.label)]);
          chip.addEventListener("click", function () {
            pending.unit = u; pending.unitLabel = u.label;
            unitItemsBox.querySelectorAll(".cv-chip").forEach(function (c) { c.classList.remove("is-selected"); });
            chip.classList.add("is-selected");
            redraw();
          });
          items.appendChild(chip);
        });
        unitItemsBox.appendChild(items);
      }

      // -- context --
      refineBox.appendChild(el("p", { html: "Where is it measured?" }));
      var ctxItems = el("div", { class: "cv-items" });
      CV_DATA.contexts.forEach(function (c) {
        var chip = el("button", { class: "cv-chip" }, [document.createTextNode(c.label)]);
        chip.addEventListener("click", function () {
          pending.ctx = c.label; pending.ctxKeyword = c.keyword;
          ctxItems.querySelectorAll(".cv-chip").forEach(function (cc) { cc.classList.remove("is-selected"); });
          chip.classList.add("is-selected");
          redraw();
        });
        ctxItems.appendChild(chip);
      });
      refineBox.appendChild(ctxItems);
      card.appendChild(refineBox);
    }

    card.appendChild(linksP);
    card.appendChild(hintP);
    redraw();

    if (!v.dwc) {
      card.appendChild(el("p", { html:
        "Producing NetCDF? Also check the matching <a href=\"https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html\" target=\"_blank\" rel=\"noopener\">CF Standard Name</a> (NVS collection P07)." }));
    }
    var addBtn = el("button", { class: "cv-add" }, [document.createTextNode("+ Add to my list")]);
    addBtn.addEventListener("click", function () {
      addSelection("eov", { label: v.name, group: group, detail: v, unitLabel: pending.unitLabel, unitTerm: pending.unit, ctx: pending.ctx });
      addBtn.disabled = true;
      addBtn.textContent = "Added ✓";
    });
    card.appendChild(addBtn);
    container.appendChild(card);
  }

  // ---- Instrument / Platform steps (same shape) -------------------------
  function renderTermGroups(container, dataKey, stepLabel, groupIntro) {
    container.innerHTML = "";
    if (groupIntro) container.appendChild(el("p", { html: groupIntro }));
    var groups = el("div", { class: "cv-groups" });
    Object.keys(CV_DATA[dataKey]).forEach(function (g) {
      groups.appendChild(el("button", {
        class: "cv-chip", onclick: function () { renderTermItems(container, dataKey, stepLabel, g, groupIntro); }
      }, [document.createTextNode(g)]));
    });
    container.appendChild(groups);
  }

  function renderTermItems(container, dataKey, stepLabel, group, groupIntro) {
    container.innerHTML = "";
    var crumb = el("div", { class: "cv-breadcrumb" });
    crumb.appendChild(el("a", { onclick: function () { renderTermGroups(container, dataKey, stepLabel, groupIntro); } },
      [document.createTextNode("← categories")]));
    crumb.appendChild(document.createTextNode(" / " + group));
    container.appendChild(crumb);

    var items = el("div", { class: "cv-items" });
    CV_DATA[dataKey][group].forEach(function (t) {
      items.appendChild(el("button", {
        class: "cv-chip", onclick: function () { renderTermCard(container, dataKey, stepLabel, group, groupIntro, t); }
      }, [document.createTextNode(t.label)]));
    });
    container.appendChild(items);
  }

  function renderTermCard(container, dataKey, stepLabel, group, groupIntro, t) {
    renderTermItems(container, dataKey, stepLabel, group, groupIntro);
    var card = el("div", { class: "cv-card" });
    card.appendChild(el("h4", {}, [document.createTextNode(t.label)]));
    if (t.note) card.appendChild(el("p", { html: t.note }));
    card.appendChild(el("p", { html: t.code
      ? termLine(t, "Recommended term:")
      : "<a href=\"" + t.url + "\" target=\"_blank\" rel=\"noopener\">Browse the full " + t.collection + " collection on NVS</a>." }));
    if (dataKey === "instruments") {
      card.appendChild(el("p", { html:
        "Know the exact manufacturer/model? Drill down in the " +
        "<a href=\"https://vocab.nerc.ac.uk/collection/L22/current/\" target=\"_blank\" rel=\"noopener\">SeaVoX Device Catalogue (L22)</a>." }));
    }
    var addBtn = el("button", { class: "cv-add" }, [document.createTextNode("+ Add to my list")]);
    addBtn.addEventListener("click", function () {
      addSelection(stepLabel, { label: t.label, group: group, detail: t });
      addBtn.disabled = true;
      addBtn.textContent = "Added ✓";
    });
    card.appendChild(addBtn);
    container.appendChild(card);
  }

  // ---- Summary -----------------------------------------------------------
  function addSelection(stepKey, item) {
    state[stepKey].push(item);
    renderSummary();
  }

  function removeSelection(stepKey, idx) {
    state[stepKey].splice(idx, 1);
    renderSummary();
  }
  window.cvRemove = removeSelection;

  function renderSummary() {
    var box = document.getElementById("cv-summary-content");
    var total = state.eov.length + state.instrument.length + state.platform.length;
    if (!total) {
      box.innerHTML = "<p class=\"cv-summary__empty\">Nothing selected yet &mdash; make a choice above and click &ldquo;Add to my list&rdquo; to build your summary.</p>";
      return;
    }
    box.innerHTML = "";
    var sections = [
      ["eov", "Variables (EOV/ECV)"],
      ["instrument", "Instruments"],
      ["platform", "Platforms"]
    ];
    sections.forEach(function (pair) {
      var key = pair[0], title = pair[1];
      if (!state[key].length) return;
      box.appendChild(el("strong", {}, [document.createTextNode(title)]));
      var ul = el("ul");
      state[key].forEach(function (item, idx) {
        var refinements = [item.unitLabel, item.ctx].filter(Boolean).join(", ");
        var li = el("li", { html: item.label +
          (refinements ? " <em>(" + refinements + ")</em>" : "") + " &rarr; " +
          (item.detail.a05 ? item.detail.a05.collection + ": " + item.detail.a05.label :
           item.detail.collection ? item.detail.collection + ": " + item.detail.label : "") });
        var rm = el("span", { class: "cv-remove" }, [document.createTextNode("remove")]);
        rm.addEventListener("click", function () { removeSelection(key, idx); });
        li.appendChild(rm);
        ul.appendChild(li);
      });
      box.appendChild(ul);
    });
  }

  window.cvCopySummary = function () {
    var lines = [];
    if (state.eov.length) {
      lines.push("Essential Ocean/Climate Variables and controlled vocabulary terms:");
      state.eov.forEach(function (item) {
        var v = item.detail;
        var refinements = [item.unitLabel, item.ctx].filter(Boolean).join(", ");
        var suffix = refinements ? " [" + refinements + "]" : "";
        if (v.dwc) { lines.push("- " + item.label + suffix + ": Darwin Core / OBIS (biological occurrence data)"); return; }
        var p01 = buildSearchUrl("P01", v.name);
        if (v.a05) lines.push("- " + item.label + suffix + ": NVS " + v.a05.collection + " \"" + v.a05.label + "\" (" + v.a05.url + "); precise parameter via NVS P01 search (" + p01 + ")");
        else lines.push("- " + item.label + suffix + ": precise parameter via NVS P01 search (" + p01 + ")");
      });
    }
    if (state.instrument.length) {
      lines.push("", "Instruments (SeaDataNet device categories, NVS L05):");
      state.instrument.forEach(function (item) {
        lines.push("- " + item.label + ": " + item.detail.url);
      });
    }
    if (state.platform.length) {
      lines.push("", "Platforms (SeaVoX Platform Categories, NVS L06):");
      state.platform.forEach(function (item) {
        lines.push("- " + item.label + ": " + item.detail.url);
      });
    }
    var text = lines.join("\n");
    var status = document.getElementById("cv-copy-status");
    if (!text) { status.textContent = "Nothing to copy yet."; return; }
    navigator.clipboard.writeText(text).then(function () {
      status.textContent = "Copied!";
      setTimeout(function () { status.textContent = ""; }, 2500);
    }, function () {
      status.textContent = "Copy failed — select the summary text manually.";
    });
  };

  // ---- init ----------------------------------------------------------
  renderEovGroups(document.querySelector('[data-body="eov"]'));
  renderTermGroups(document.querySelector('[data-body="instrument"]'), "instruments", "instrument",
    "Grouped by SeaDataNet device category (NVS L05).");
  renderTermGroups(document.querySelector('[data-body="platform"]'), "platforms", "platform",
    "Grouped by SeaVoX Platform Category (NVS L06).");
})();
</script>



## Notes sur les recommandations ci-dessus

- Les **variables essentielles (A05)** proviennent du vocabulaire de variables essentielles du programme AtlantOS dans NVS — un terme d'ancrage pratique pour les EOV du GOOS / ECV du GCOS, mais AtlantOS couvrait uniquement la physique et la biogéochimie; les EOV du groupe Biologie et écosystèmes n'y figurent donc pas. Pour celles-ci, utilisez **Darwin Core** et inscrivez vos données dans **[OBIS](https://obis.org/)** (voir la page [Dictionnaire de variables](dictionnaire.fr.md)).
- Un terme marqué **« apparenté, pas exact »** est le concept de variable essentielle le plus proche disponible, pas un synonyme parfait — indiquez-le dans votre propre documentation si vous l'utilisez.
- Les **instruments** sont regroupés selon les [catégories d'appareils SeaDataNet (NVS L05)](https://vocab.nerc.ac.uk/collection/L05/current/); une fois la marque et le modèle exacts connus, le [catalogue d'appareils SeaVoX (L22)](https://vocab.nerc.ac.uk/collection/L22/current/) permet d'aller un niveau plus loin.
- Les **plateformes** utilisent les [catégories de plateformes SeaVoX (NVS L06)](https://vocab.nerc.ac.uk/collection/L06/current/) — le même vocabulaire utilisé dans SeaDataNet et la plupart des infrastructures de données marines européennes.
- Vous produisez des fichiers NetCDF? Associez votre choix de paramètre au [CF Standard Name](https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html) correspondant (collection NVS P07).

Des questions, ou un terme qui ne trouve pas sa place ci-dessus? [Ouvrez une issue](https://github.com/cioos-siooc/cioos-siooc-guide/issues) ou écrivez à info@cioos.ca.
