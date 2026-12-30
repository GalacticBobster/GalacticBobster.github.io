---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}


<style>
.two-col{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:2rem 1.75rem;margin:.75rem 0 2rem}
.two-col .card img{background:#e4e9ee;color:#5b6770;font-size:.8em;text-align:center;width:100%;aspect-ratio:8/5;object-fit:cover;border-radius:4px;display:block;margin-bottom:.7rem}
.two-col .card h4{margin:0 0 .35rem;font-size:1.1em;line-height:1.25}
.two-col .card p{margin:0;font-size:.85em;line-height:1.5}
.two-col .wide{grid-column:1/-1}
.two-col .wide img{aspect-ratio:2/1}
.two-col .card p.with{font-style:italic;opacity:.75;margin-bottom:.3rem}
@media(max-width:600px){.two-col{grid-template-columns:1fr}}
</style>

[Research](#research-projects){: .btn} [Collaborations](#collaborations){: .btn} [Impact](#impact-projects){: .btn}

## Research
{: #research-projects}

### Weather forecasting and lake-atmosphere interactions

<div class="two-col" markdown="1">

<div class="card wide" markdown="1">
<img src="/images/cloud3d_2024113018_f001-f060.gif" alt="Animation of simulated clouds over the Great Lakes">
<h4>Coupling the Great Lakes to operational forecasts</h4>
<p class="with">With Christiane Jablonowski, Ufuk Turuncoglu and colleagues</p>

Coupling the FVCOM-CICE lake model to NOAA's Unified Forecast System to better represent the lakes in short-range forecasts. [Preprint](https://essopenarchive.org/doi/full/10.22541/essoar.15008259/v1)

</div>

<div class="card" markdown="1">
<img src="/images/lake_representation.png" alt="One lake drawn frozen, at one temperature, and in detail">
<h4>How forecasts see the lakes</h4>

Testing how sensitive lake-atmosphere interactions are to the way the Great Lakes are represented in NOAA's forecast system. Paper in preparation.

</div>

<div class="card" markdown="1">
<img src="/images/lake_isotopes.png" alt="Water vapor rising from a lake and raining out of a summer storm">
<h4>Tracing summer storms</h4>

Using water isotopes to follow lake-atmosphere interactions during summer storms. Paper in preparation.

</div>

</div>

### AI weather models

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/ptq_planet.png" alt="A planet with smooth and simplified weather">
<h4>Quantization of AI weather models</h4>
<p class="with">With Swastik Bhattacharya, UT Dallas, and Christiane Jablonowski</p>

Lowering the numerical precision of two AI weather models, DLWP and FourCastNet, without retraining, and testing 60-hour forecasts. [Paper](https://arxiv.org/abs/2610.02511), [code](https://doi.org/10.5281/zenodo.21969498)

</div>

<div class="card" markdown="1">
<img src="/images/eval_deep.png" alt="A growing atmospheric wave">
<h4>Physical consistency of AI weather models</h4>

Working with AI emulators of atmospheric dynamics, after taking part in the Dynamical Core Model Intercomparison Project. [Blog](https://medium.com/@ananyo0806/ai-powered-weather-forecasting-for-india-d763dfdffbc3)

</div>

</div>

### Jupiter with NASA Juno

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/mwr_aurora.png" alt="Electrons entering Jupiter's aurora">
<h4>Jupiter's aurora with Juno</h4>
<p class="with">With the Juno team</p>

Microwave evidence of high-energy electrons raining into Jupiter's polar atmosphere. Part of the Juno radio occultation team, which received a NASA Group Achievement Award. [Paper](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024JA033431)

</div>

<div class="card" markdown="1">
<img src="/images/alkali_metals.png" alt="Sodium and potassium at Jupiter compared with the Sun">
<h4>Jupiter's deep atmosphere</h4>
<p class="with">With the Juno team</p>

Juno microwave data revealed highly depleted alkali metals, a clue to how Jupiter formed. [Paper](https://iopscience.iop.org/article/10.3847/2041-8213/ace115), [abundance chart](/images/protostar.png)

</div>

</div>

### Terrestrial planets and the Moon

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/arco.png" alt="Stacked grids of Mars data">
<h4>ARCO-Mars</h4>

Three Mars reanalysis datasets (EMARS, OpenMARS and MACDA) in one cloud-optimized archive. [Preprint](https://arxiv.org/abs/2606.21701), [Hugging Face](https://huggingface.co/ananyo01), [Earthmover](https://app.earthmover.io/marketplace/providers/arco-planetary)

</div>

<div class="card" markdown="1">
<img src="/images/thz_mars.png" alt="Signals passing through the Martian atmosphere">
<h4>Dust and water on Mars</h4>
<p class="with">With Cheng Li, Nilton Renno, Sushil Atreya and David Sweeney</p>

Probing the Martian atmosphere with far-infrared signals sent between spacecraft. [Paper](https://www.mdpi.com/2072-4292/15/18/4574)

</div>

<div class="card" markdown="1">
<img src="/images/moon_plasma.png" alt="A rover with a probe on the Moon">
<h4>Plasma around the Moon</h4>
<p class="with">With Omar Leon, Shirsh Soni, Keshav Tripathi and Jim Raines</p>

Investigating plasma interactions in lunar orbit and near the surface.

</div>

<div class="card" markdown="1">
<img src="/images/venus_soir.png" alt="A spacecraft watching the Sun through Venus's atmosphere">
<h4>Venus with SPICAV/SOIR</h4>
<p class="with">With Arnaud Mahieux, Arianna Piccialli, Ann Carine Vandaele and colleagues</p>

Observations indicate that carbon dioxide reaches saturation below the homopause.

</div>

</div>

## Collaborations
{: #collaborations}

### Mission concepts

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/trex_asteroid.png" alt="A small spacecraft studying an asteroid that is briefly orbiting Earth">
<h4>TREx</h4>
<p class="with">Led by Arthur Chadwick, Cornell, and Adrienne Rudolph, Maryland</p>

A CubeSat concept to meet and study an asteroid temporarily captured by Earth. Presented at the IAA Planetary Defense Conference 2025. [Paper](https://www.researchgate.net/publication/391492232_A_Temporarily-Captured_Orbiter_Rendezvous_Explorer_Remote_Sensing_Mission)

</div>

<div class="card" markdown="1">
<img src="/images/satellite_occ.png" alt="Satellites sounding Mars">
<h4>MaROON</h4>
<p class="with">Led by Andrew Lewis</p>

A concept for a Mars radio occultation observation network, presented at AIAA SciTech 2025.

</div>

</div>

### Jupiter's atmosphere

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/alkali_ions.png" alt="Ions in Jupiter's deep atmosphere">
<h4>Ions in Jupiter's deep atmosphere</h4>
<p class="with">Led by Yury Aglyamov</p>

How negative ions change our picture of sodium and potassium deep inside Jupiter. [Paper](https://www.sciencedirect.com/science/article/pii/S0019103524003944)

</div>

<div class="card" markdown="1">
<img src="/images/upperatmosphere_aurora.png" alt="Jupiter's upper atmosphere">
<h4>Methane high above Jupiter</h4>
<p class="with">Led by James Sinclair</p>

Infrared spectra that better pin down how methane varies with height at mid-to-high latitudes. [Paper](https://iopscience.iop.org/article/10.3847/PSJ/ad9d42/meta)

</div>

</div>

## Impact
{: #impact-projects}

### Community science

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/calcasieu_river.png" alt="A fishing boat towing an underwater microphone">
<h4>Sound of the Calcasieu River</h4>
<p class="with">With the Habitat Recovery Project and AGU Thriving Earth Exchange</p>

An 18-month community project on underwater noise and sustainable fisheries in Louisiana. [Project page](https://thrivingearthexchange.org/project/cameron-la/)

</div>

<div class="card" markdown="1">
<img src="/images/uhi.png" alt="A city warmer than its surroundings">
<h4>Heat in Boynton Beach</h4>
<p class="with">With the City of Boynton Beach and AGU Thriving Earth Exchange</p>

Studying the urban heat island and strategies for heat resilience in Florida. [Project page](https://thrivingearthexchange.org/project/boynton-beach-fl-2/)

</div>

</div>

### Business and entrepreneurship

<div class="two-col" markdown="1">

<div class="card" markdown="1">
<img src="/images/africa_space.png" alt="Satellites over Africa">
<h4>The space-faring Africa</h4>
<p class="with">Led by José Ferreira</p>

Africa's commercial space industry and its readiness for innovation-driven investment. [Paper](https://doi.org/10.1089/space.2021.0026)

</div>

<div class="card" markdown="1">
<img src="/images/incubator.png" alt="A newborn in an incubator warmed from below">
<h4>Neonatal incubator</h4>
<p class="with">With M-HEAL and the Michigan Center for Entrepreneurship</p>

An incubator that needs no electricity, for places without reliable power. [Student spotlight](https://cfe.umich.edu/student-spotlight-ananyo-bhattacharya/)

</div>

</div>
