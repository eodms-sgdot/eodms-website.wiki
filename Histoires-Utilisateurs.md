[english](https://github.com/eodms-sgdot/eodms-website/wiki/User-Stories)

## [SIKU Maps](https://siku.org/)

<img alt="SIKU Maps logo" src="https://storage.googleapis.com/images.siku.org/production/Photos/0W8A1888.MOV.14_18_31_00.Still001.webp" width="350" />
<img width="350" alt="image" src="https://github.com/user-attachments/assets/ad155518-6bff-4edb-bd65-2c8fed9de483" />

- Organisation : [SIKU Maps](https://siku.org/) un projet de la [Arctic Eider Society](https://www.arcticeider.com/)
- Application : [SIKU: The Indigenous Knowledge App](https://siku.org/); également disponible sur les App Store iOS et Android
- Flux : Recherche, commande et recuperation machine-a-machine entierement automatisees avec [eodms-py](https://github.com/eodms-sgdot/eodms-py).
- Retroaction : Forte valeur operationnelle et usage radar soutenu pour la connaissance marine et de la glace de mer.
- Impact : Une livraison MCR fiable soutient le mandat de SIKU pour la securite sur la glace de mer, les deplacements et la prise de decision marine menee par les communautes autochtones; les pannes reduisent rapidement la fraicheur des donnees et la confiance des communautes.
- La journalisation suit les images demandees et les zones d'utilisation, ce qui confirme une adoption etendue dans le Nord.
- En 2025-2026, SIKU a servi plus de 45 millions de tuiles de carte demandees, dont plus de 24 millions pour la couche radar (S1 et MCR), et plus de 16 millions pour Sentinel-2.
- L'usage radar se poursuit en 2025, ce qui renforce le besoin d'un filtrage rapide zone/periode, d'une visibilite claire donnees ouvertes versus acces approuve, et de parcours de livraison fiables vers les flux SIKU.

## [driftnoise.com](https://driftnoise.com/)

<img alt="" src="https://driftnoise.com/images/start-carousel/icysea_radarupdates_reaching_ice_jakob_buenger.webp" width="350">

- Organisation : [https://driftnoise.com/](https://driftnoise.com) (Allemagne)
- Application : [IcySea](https://icysea.app/) affiche des informations sur les glaces quasi en temps reel pour des usages operationnels dans les regions polaires.
- Flux : Integration operationnelle de MCR via l'API EODMS.
- Retroaction : Tres positive depuis le passage de l'ancienne API de commande vers la nouvelle API ([eodms-py](https://github.com/eodms-sgdot/eodms-py)).
- Impact : Des mises a jour MCR rapides renforcent les decisions de navigation en Arctique/Antarctique; les pannes sont detectees rapidement et vieillissent la connaissance situationnelle SAR.

> "We run the sea ice information webapp IcySea for ships in the Arctic and Antarctic. One of our data layers is a map overlay of RCM imagery. Especially for Canadian and Arctic waters, RCM is a vital source of SAR data to our users, including the Canadian Coast Guard. To provide this service, we regularly search for new RCM imagery through your API and download anything new immediately. By doing that, outages make themselves known very fast, and the average age of SAR information in the Arctic deteriorates quickly. In those cases, we try to find the cause of the issue and inform users when required. Inside our team there was very positive feedback for the recent change away from the old ordering system towards the new API that allows us to explore and download data more quickly."

## [NOAA NESDIS STAR Water Surface Conditions](https://www.star.nesdis.noaa.gov/socd/mecb/sar/index.php)

<img height="350" alt="noaa2" src="https://github.com/user-attachments/assets/79847def-b210-4f9a-8624-f8ac2a9acbb9" />
<img height="350" alt="noaa1" src="https://github.com/user-attachments/assets/8926b397-c063-4ed5-ba40-d5bee5797dd2" />

- Organisation : NOAA NESDIS STAR 
- S'appuie fortement sur les donnees MCR en temps quasi reel pour calculer les vitesses du vent a la surface de l'ocean a haute resolution, les vitesses du vent des cyclones tropicaux et la classification de la glace de mer/lacustre.
- Flux : Integration operationnelle via les API EODMS.
- Impact : Entre juin 2025 et juin 2026, STAR a traite plus de 168 000 images MCR pour soutenir une variete d'utilisateurs operationnels, notamment la Division nationale des glaces, la National Weather Service, le Alaska Sea Ice Program, l'Alaska Weather Service et le NOAA/NWS Ocean Prediction Center.
- Retroaction : La fine resolution de MCR et sa couverture etendue fournissent des informations precieuses sur les [vents des fentes](https://www.star.nesdis.noaa.gov/socd/mecb/sar/sarwinds_rcm_rs2.php), les [profils radiaux des vents des cyclones tropicaux](https://www.star.nesdis.noaa.gov/socd/mecb/sar/sarwinds_tropical.php?year=latest) et l'emplacement et le caractere de la lisiere des glaces de mer indisponible aupres d'aucun autre capteur.
