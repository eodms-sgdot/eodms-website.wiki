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

- RADARSAT Constellation Missions (RCM): Search and download of image products. 
  - Open Data is tagged with flag, `Public Good = true` which includes all 16-metre resolution products over international land as well as 100-metre over ocean waters.
  - Full resolution imagery can be accessed by [becoming a vetted user](https://www.asc-csa.gc.ca/eng/satellites/radarsat/access-to-data/how-to-become-a-user.asp)
- [User stories](https://github.com/eodms-sgdot/eodms-website/wiki/User-Stories)
- [Canada's Near-Real-Time Sentinel Mirror](https://registry.opendata.aws/sentinel-products-ca-mirror/)
- Search-only of Level-0 RADARSAT-1, RADARSAT-2 acquisitions including footprints and previews.
- Search and download of RADARSAT-1 Open Data Products, includes direct download links to [Level 1 COGs on AWS Open Dataset Registry](https://registry.opendata.aws/radarsat-1/)
- [National Air Photo Library (NAPL)](https://www.nrcan.gc.ca/earth-sciences/geomatics/satellite-imagery-air-photos/9265):
  - Search and payment order submission to order desk
  - Free and open air photos over [Ring of Fire region of Ontario, the Tuktoyuktuk NWT regions, as well as photos over Indigenous Residential Schools are free for digital download](https://www.youtube.com/watch?v=c5Ot2MthlI8).
- Canada Lands Air Photos
- [Emergency Flood and Ice-Breakup Maps](https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/EGS/) produced by the [Emergency Geomatics Service (EGS) for the Government Operations Centre at Public Safety Canada](https://www.nrcan.gc.ca/science-and-data/science-and-research/natural-hazards/floods-river-ice-break/10660)
- Advanced Very High Resolution Radiometer (AVHRR) Data: The L1 data acquired from various stations in Canada from 2013 to now is available at (https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/avhrr/). The `L0 HRPT` that was acquired from Prince Albert Satellite Station from 1983 to 2014 is available at `s3://noaa-raw`. 

## GC Only 🇨🇦 and Indigenous Peoples 🍃

- Imagery acquired from the [NMSO4️⃣EO](https://github.com/eodms-sgdot/eodms-website/wiki/NMSO4EO)

## GC Only 🇨🇦

- RCM and RADARSAT-2 image products ordered by Government of Canada. Email EODMS username from your Government of Canada email address to [R-SAT (ASC/CSA)](mailto:r-sat@asc-csa.gc.ca). This will also provide access to ALOS-2 mirror products. Email EODMS username from your Government of Canada email address to the [EODMS Mailbox](mailto:eodms-sgdot@nrcan-rncan.gc.ca)
---

# SGDOT

Le Système de gestion des données d'observation de la Terre (SGDOT) est le système d'archivage et d'accès du gouvernement du Canada aux images fédérales d'observation de la Terre, y compris les photos aériennes et les images satellite. Le système est géré par le [Centre canadien de cartographie et d'observation de la Terre (CCCOT) ](https://ressources-naturelles.canada.ca/science-et-donnees/centre-canadien-de-cartographie-et-dobservation-de-la-terre/25737) relevant de Ressources naturelles Canada (RNCan). Les données ouvertes (par exemple Sentinel, RADARSAT) sont également reflétées dans le [AWS Open Dataset Registry](https://registry.opendata.aws/?search=managedBy:natural%20resources%20canada) ainsi que sur [GEO.ca](https://geo.ca/fr/accueil/).

# Contexte

Avec sa vaste masse continentale et le plus long littoral du monde, le Canada s'appuie sur l'imagerie satellitaire pour gérer ses terres et ses frontières. Fournir ces données géospatiales de base aux Canadiens est un mandat de RNCan.

# Investissements

RNCan gère ses archives de données de stations satellitaires au sol, en partenariat avec le secteur privé, depuis 1972. Des investissements récents ont été réalisés par le [Budget 2012 (terminé)](https://budget.canada.ca/2012/plan/chap3-1-fra.html#a49) qui a livré quatre (4) nouvelles antennes de 13 mètres ainsi que le SGDOT, ainsi que le [Budget 2021 (actif)](https://www.budget.canada.ca/2021/report-rapport/p2-en.html#91) qui vise à ajouter plus de capacité d'antenne et à améliorer les services de données à l'aide de [Normes relatives au numérique](https://www.canada.ca/fr/gouvernement/systeme/gouvernement-numerique/normes-numeriques-gouvernement-canada.html), y compris la migration vers les [API de l'OGC](https://ogcapi.ogc.org/), en adaptant [la stratégie cloud du GC](https://www.canada.ca/fr/gouvernement/systeme/gouvernement-numerique/innovations-gouvernementales-numeriques/services-informatique-nuage/strategie-adoption-informatique-nuage-mise-a-jour-2023.html); et publier davantage de [données prêtes à être analysées](https://ceos.org/ard/).

# Service

## Publique

- Missions de la Constellation RADARSAT (MCR) : Recherche et téléchargement d'images.
 - Les données ouvertes sont affichées avec « Bien public = vrai » ce qui inclut tous les produits avec une résolution de 16 mètres couvrant les terres internationales ainsi que les images de 100 mètres au-dessus des océans.
 - Les images en pleine résolution sont accessibles en [devenant un utilisateur approuvé](https://www.asc-csa.gc.ca/fra/satellites/radarsat/acces-aux-donnees/comment-devenir-utilisateur.asp)
- [Miroir Sentinel en temps quasi réel du Canada](https://registry.opendata.aws/sentinel-products-ca-mirror/)
- Recherche uniquement des acquisitions RADARSAT-1 et RADARSAT-2 de niveau 0, y compris les empreintes et les aperçus.
- Recherche et téléchargement des produits de données ouvertes RADARSAT-1, comprend un lien vers [les COG de niveau 1 sur AWS](https://registry.opendata.aws/radarsat-1/)
- [Photothèque nationale de l'air (NAPL)](https://www.rncan.gc.ca/earth-sciences/geomatics/satellite-imagery-air-photos/9265) :
 - Recherche et soumission des ordres de paiement au bureau des commandes NAPL
 - Des photos gratuites et ouvertes de [la région du Cercle de feu de l'Ontario, les régions de Tuktoyuktuk des Territoires du Nord-Ouest, ainsi que des photos des pensionnats autochtones peuvent être téléchargées gratuitement](https://www.youtube.com/watch?v=c5Ot2MthlI8).
- [Photos aériennes des Terres du Canada]
- [Cartes d'urgence des inondations et des débâcles de glace](https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/EGS/) produites par le [Service géomatique d'urgence (EGS) pour le Centre des opérations du gouvernement à Sécurité publique Canada](https://www.rncan.gc.ca/science-and-data/science-and-research/natural-hazards/floods-river-ice-break/10660)
- [Données du radiomètre avancé à très haute résolution (AVHRR)](https://data.eodms-sgdot.nrcan-rncan.gc.ca/public/avhrr/) de la NOAA livrées par Environnement Canada

## GC 🇨🇦 et peuples autochtones 🍃, uniquement

- Images acquises auprès du [NMSO4️⃣EO](https://github.com/eodms-sgdot/eodms-website/wiki/NMSO4EO)

## GC uniquement 🇨🇦

- Produits d'images RADARSAT-2 et MCR commandés par le gouvernement du Canada. Envoyez le nom d'utilisateur SGDOT à partir de votre adresse électronique du gouvernement du Canada à [R-SAT (ASC/CSA)](mailto:r-sat@asc-csa.gc.ca)
- Produits miroir ALOS-2. Envoyez le nom d'utilisateur SGDOT à partir de votre adresse électronique du gouvernement du Canada à [EODMS-SGDOT](mailto:eodms-sgdot@nrcan-rncan.gc.ca)