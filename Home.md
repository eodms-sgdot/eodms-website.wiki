[(français)](https://github.com/eodms-sgdot/eodms-website/wiki/Home#sgdot)

<img width="400" alt="logo" src="https://github.com/user-attachments/assets/ac54c00f-06bf-46a1-9069-89051f1eb7c0" />

# EODMS

The Earth Observation Data Management System (EODMS) is the Government of Canada's archive and access system for federal Earth observation images including air photos and satellite imagery. The system is operated by [Canada Centre for Mapping and Earth Observation (CCMEO)](https://natural-resources.canada.ca/research-centres-and-labs/canada-centre-for-mapping-and-earth-observation/25735) under Natural Resources Canada (NRCan). Open data (e.g. Sentinel, RADARSAT) is also mirrored on the [AWS Open Dataset Registry](https://registry.opendata.aws/?search=managedBy:natural%20resources%20canada) as well as [GEO.ca](https://geo.ca/home/).

# Context

With its large landmass and the longest coastline in the world, Canada relies on satellite imagery to manage its land and borders. Providing this core geospatial data to Canadians is a mandate of NRCan. 

# Investments

NRCan has managed its satellite ground stations and EO data archive through numerous investments and private sector partnership since 1972. [Budget 2012 (Complete)](https://budget.canada.ca/2012/plan/chap3-1-eng.html#a50) delivered four (4) new 13-metre antennas as well as EODMS. [Budget 2021 (Active)](https://www.budget.canada.ca/2021/report-rapport/p2-en.html#91) will add more antenna capacity, streamline EODMS using [Digital Standards](https://www.canada.ca/en/government/system/digital-government/government-canada-digital-standards.html) including migration to [OGC APIs](https://ogcapi.ogc.org/), aligning to the [GC Cloud Strategy](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/cloud-services/cloud-adoption-strategy-2023-update.html); and publishing more [standardized CEOS analysis ready data](https://ceos.org/ard/).

# Services

## Public

- Search across all missions and collections via the [website](https://www.eodms-sgdot.nrcan-rncan.gc.ca/), [QGIS](https://github.com/eodms-sgdot/eodms-website/wiki/Search-Service#using-the-search-service-in-qgis), [STAC Browser](https://radiantearth.github.io/stac-browser/#/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search), or [CLI](https://github.com/eodms-sgdot/eodms-cli).
- Download data from the [website](https://www.eodms-sgdot.nrcan-rncan.gc.ca/), [CLI](https://github.com/eodms-sgdot/eodms-cli) or [eodms-py](https://github.com/eodms-sgdot/eodms-py).
- RADARSAT Constellation Mission (RCM): Search and download imagery products.
  - Open data products include all 16-metre resolution products over international land, as well as 100-metre products over ocean waters.
  - Full-resolution imagery is available to [vetted users](https://www.asc-csa.gc.ca/eng/satellites/radarsat/access-to-data/how-to-become-a-user.asp).
- [Canada's Near-Real-Time Sentinel Mirror](https://registry.opendata.aws/sentinel-products-ca-mirror/)
- Search Level-0 RADARSAT-1 and RADARSAT-2 acquisitions, including footprints and previews.
- Search and download RADARSAT-1 Open Data Products, or generate Level-1 products through the [RADARSAT-1 processing service](https://github.com/eodms-sgdot/radarsat-notebooks/blob/main/examples/radarsat1_l1_processing.ipynb).
- [National Air Photo Library (NAPL)](https://www.nrcan.gc.ca/earth-sciences/geomatics/satellite-imagery-air-photos/9265):
  - Search the collection and submit payment orders to the order desk.
  - Free digital air photos are available for the [Ring of Fire region of Ontario, the Tuktoyuktuk NWT regions, and Indigenous Residential Schools](https://www.youtube.com/watch?v=c5Ot2MthlI8).
- Canada Lands air photos.
- [Emergency Flood and Ice-Breakup Maps](https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/EGS/), produced by the [Emergency Geomatics Service (EGS) for the Government Operations Centre at Public Safety Canada](https://www.nrcan.gc.ca/science-and-data/science-and-research/natural-hazards/floods-river-ice-break/10660).
- Advanced Very High Resolution Radiometer (AVHRR) data: L1 data acquired from stations across Canada from 2013 to the present is available at https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/avhrr/. `L0 HRPT` data acquired from the Prince Albert Satellite Station from 1983 to 2014 is available at `s3://noaa-raw`.

## GC Only 🇨🇦 and Indigenous Peoples 🍃

- Imagery acquired through [NMSO4️⃣EO](https://github.com/eodms-sgdot/eodms-website/wiki/NMSO4EO).

## GC Only 🇨🇦

- Access RCM and RADARSAT-2 imagery ordered by the Government of Canada by emailing your EODMS username from your Government of Canada email address to [R-SAT (ASC/CSA)](mailto:r-sat@asc-csa.gc.ca).
- The same process also provides access to ALOS-2 mirror products through the [EODMS Mailbox](mailto:eodms-sgdot@nrcan-rncan.gc.ca).
---

# SGDOT

Le Système de gestion des données d'observation de la Terre (SGDOT) est le système d'archivage et d'accès du gouvernement du Canada aux images fédérales d'observation de la Terre, y compris les photos aériennes et les images satellite. Le système est géré par le [Centre canadien de cartographie et d'observation de la Terre (CCCOT) ](https://ressources-naturelles.canada.ca/science-et-donnees/centre-canadien-de-cartographie-et-dobservation-de-la-terre/25737) relevant de Ressources naturelles Canada (RNCan). Les données ouvertes (par exemple Sentinel, RADARSAT) sont également reflétées dans le [AWS Open Dataset Registry](https://registry.opendata.aws/?search=managedBy:natural%20resources%20canada) ainsi que sur [GEO.ca](https://geo.ca/fr/accueil/).

# Contexte

Avec sa vaste masse continentale et le plus long littoral du monde, le Canada s'appuie sur l'imagerie satellitaire pour gérer ses terres et ses frontières. Fournir ces données géospatiales de base aux Canadiens est un mandat de RNCan.

# Investissements

RNCan gère ses archives de données de stations satellitaires au sol, en partenariat avec le secteur privé, depuis 1972. Des investissements récents ont été réalisés par le [Budget 2012 (terminé)](https://budget.canada.ca/2012/plan/chap3-1-fra.html#a49) qui a livré quatre (4) nouvelles antennes de 13 mètres ainsi que le SGDOT, ainsi que le [Budget 2021 (actif)](https://www.budget.canada.ca/2021/report-rapport/p2-en.html#91) qui vise à ajouter plus de capacité d'antenne et à améliorer les services de données à l'aide de [Normes relatives au numérique](https://www.canada.ca/fr/gouvernement/systeme/gouvernement-numerique/normes-numeriques-gouvernement-canada.html), y compris la migration vers les [API de l'OGC](https://ogcapi.ogc.org/), en adaptant [la stratégie cloud du GC](https://www.canada.ca/fr/gouvernement/systeme/gouvernement-numerique/innovations-gouvernementales-numeriques/services-informatique-nuage/strategie-adoption-informatique-nuage-mise-a-jour-2023.html); et publier davantage de [données prêtes à être analysées](https://ceos.org/ard/).

# Service

## Publique

- Rechercher dans l'ensemble des missions et des collections via le [site Web](https://www.eodms-sgdot.nrcan-rncan.gc.ca/), [QGIS](https://github.com/eodms-sgdot/eodms-website/wiki/Search-Service#using-the-search-service-in-qgis), le [navigateur STAC](https://radiantearth.github.io/stac-browser/#/external/www.eodms-sgdot.nrcan-rncan.gc.ca/search), ou la [CLI](https://github.com/eodms-sgdot/eodms-cli).
- Télécharger les données depuis le [site Web](https://www.eodms-sgdot.nrcan-rncan.gc.ca/), la [CLI](https://github.com/eodms-sgdot/eodms-cli) ou [eodms-py](https://github.com/eodms-sgdot/eodms-py).
- Mission de la Constellation RADARSAT (MCR) : rechercher et télécharger des produits d'imagerie.
 - Les produits de données ouvertes comprennent tous les produits de 16 mètres de résolution au-dessus des terres internationales, ainsi que les produits de 100 mètres au-dessus des eaux océaniques.
 - Les images en pleine résolution sont accessibles aux [utilisateurs approuvés](https://www.asc-csa.gc.ca/fra/satellites/radarsat/acces-aux-donnees/comment-devenir-utilisateur.asp).
- [Miroir Sentinel en temps quasi réel du Canada](https://registry.opendata.aws/sentinel-products-ca-mirror/)
- Rechercher les acquisitions RADARSAT-1 et RADARSAT-2 de niveau 0, y compris les empreintes et les aperçus.
- Rechercher et télécharger les produits de données ouvertes RADARSAT-1, ou générer des produits de niveau 1 à l'aide du [service de traitement RADARSAT-1](https://github.com/eodms-sgdot/radarsat-notebooks/blob/main/examples/radarsat1_l1_processing.ipynb).
- [Photothèque nationale de l'air (NAPL)](https://www.rncan.gc.ca/earth-sciences/geomatics/satellite-imagery-air-photos/9265) :
 - Rechercher dans la collection et soumettre les ordres de paiement au bureau des commandes NAPL.
 - Des photos aériennes numériques gratuites sont offertes pour [la région du Cercle de feu de l'Ontario, les régions de Tuktoyuktuk dans les Territoires du Nord-Ouest et les pensionnats autochtones](https://www.youtube.com/watch?v=c5Ot2MthlI8).
- Photos aériennes des Terres du Canada.
- [Cartes d'urgence des inondations et des débâcles de glace](https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/EGS/), produites par le [Service géomatique d'urgence (EGS) pour le Centre des opérations du gouvernement à Sécurité publique Canada](https://www.rncan.gc.ca/science-and-data/science-and-research/natural-hazards/floods-river-ice-break/10660).
- Données du radiomètre avancé à très haute résolution (AVHRR) : les données L1 acquises par différentes stations au Canada de 2013 à aujourd'hui sont disponibles à https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/avhrr/. Les données `L0 HRPT` acquises à la station satellitaire de Prince Albert de 1983 à 2014 sont disponibles à `s3://noaa-raw`.

## GC 🇨🇦 et peuples autochtones 🍃, uniquement

- Images acquises par l'entremise du [NMSO4️⃣EO](https://github.com/eodms-sgdot/eodms-website/wiki/NMSO4EO).

## GC uniquement 🇨🇦

- Pour accéder aux produits d'imagerie RADARSAT-2 et MCR commandés par le gouvernement du Canada, envoyez votre nom d'utilisateur SGDOT à partir de votre adresse électronique du gouvernement du Canada à [R-SAT (ASC/CSA)](mailto:r-sat@asc-csa.gc.ca).
- La même démarche permet aussi d'obtenir l'accès aux produits miroir ALOS-2 par l'entremise de la [boîte aux lettres EODMS-SGDOT](mailto:eodms-sgdot@nrcan-rncan.gc.ca).