[English](https://github.com/eodms-sgdot/eodms-website/wiki/SAR-Toolbox)

# Aperçu

L’objectif du système de gestion des données d’observation de la Terre (SGDOT) est de permettre aux utilisateurs de chercher et de télécharger des produits de niveau 1 à partir d’une gamme de satellites afin de répondre à leurs besoins d’information. L’utilisation de produits de niveau 1 de satellites radar à synthèse d’ouverture (RSO) exige généralement l’emploi d’un logiciel de traitement spécialisé et un degré d’expertise élevé. Pour faciliter l’utilisation des produits de RADARSAT-2 (R2) et de la mission de la Constellation RADARSAT (MCR), le Centre Canadien de cartographie et d’observation de la Terre (CCCOT) a mis au point la Boîte à outils RSO. La Boîte à outils RSO est intégrée au SGDOT et permet aux utilisateurs de sélectionner diverses options de traitement. Comme la Boîte à outils RSO fonctionne de façon semi-automatisée, son utilisation ne nécessite pas un niveau d’interaction considérable ni un savoir-faire particulier en matière de RSO. La Boîte à outils RSO permet aux utilisateurs de définir, de sauvegarder et de réutiliser des séquences de traitement personnalisées. Le SGDOT avisera les utilisateurs lorsque le traitement sera terminé et que les produits résultants du traitement seront disponibles pour téléchargement.
Méthodes de traitement disponibles

# Méthodes de traitement

Les produits disponibles dans la Boîte à outils RSO ont été sélectionnés lors de consultations interministérielles et peuvent être regroupés comme suit : produits de prétraitement de niveau de base, pour un large audience, comme l’orthorectification, le filtrage du chatoiement, etc.; produits de niveau intermédiaire comme les décompositions polarimétriques et autres, pour permettre l’utilisation à grande échelle des nouveaux modes polarimétriques compacts (CP) de la MCR; et finalement des produits de haut niveau liés à la déformation terrestre (INSAR) et à l’étendue des glaces de lac, lesquels peuvent assister les activités opérationnelles du gouvernement du Canada (GC).

# Les méthodes

- Radiométrie
  - Calibrage radiométrique
- Orthorectification et Mosaïque
  - Fonction rationnelle
  - Mosaïque
- Filtres
  - Filtre moyen
  - Filtre Lee amélioré
  - Filtre GAMMA MAP
  - Filtre Lee
  - Filtre MMSE Touzi-Lopes
  - Filtre médian
- Utilitaires
  - Conversion complexe à détectée
  - Extraction de l'angle d'incidence
- Polarimétrie
  - Décomposition Freeman-Durden
  - Décomposition M-Chi
  - Décomposition M-Delta
  - Décomposition de Pauli
  - Décomposition polarimétrique de Touzi
  - Discriminateurs polarimetrique
  - Polarisation compacte à polarisation circulaire à (RR, RL)
  - Quadruple polarisation à polarisation compacte (RH, RV)
  - Quadruple polarisation à circulaire complète (RR, RL, LR, LL)
- Interférométrie
  - Déformation du sol
  - Très grande déformation du sol
- Étendue de la glace de lac (disponibilité indéterminée)
  - Cartographie de la fonte des lacs (dégel)
- Données prêtes à l'analyse (disponibilité indéterminée)
  - Traitement CEOS DPA

# Détails sur les méthodes de traitement et les produits dérivés

Pour des détails avancés et spécifiques sur les différentes méthodes et options de traitement, la structure de la livraison de la commande, la structure des répertoires, la convention d’appellation des fichiers et le fichier de métadonnées disponibles dans la Boîte à outils RSO, veuillez consulter la documentation d'aide directement, [SGDOT Boîte à outils RSO : Définition des méthodes et Spécification de livraison de la commande de produit](https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions_fr/SGDOT_BOR__Definition_des_methode_v1.1_utf8.htm)

# Points importants et limitations

1. Le CCCOT s'assure que la Boîte à outils RSO et les options de traitement sont rigoureux, scientifiquement prouvés, normalisés et bien testés. Cependant, Le CCCOT n'interviendra pas dans son fonctionnement par les utilisateurs et n'évaluera pas la qualité des produits livrés. En d'autres termes, Le CCCOT suppose que les utilisateurs évalueront la qualité des produits de la Boîte à outils RSO et, en plus, auront la capacité d'utiliser les produits correctement.
2. Les utilisateurs doivent être conscients que la Boîte à outils RSO peut ne pas traiter leur commande de produits en temps quasi réel (par exemple, en quelques heures). En fonction de la demande des utilisateurs et des volumes de données, la Boîte à outils RSO organisera la génération et la livraison des produits selon des délais pouvant aller de quelques minutes à plusieurs jours.
3. Le nombre maximum actuel de produits pouvant être soumis en même temps est actuellement limité à 10 produits pour les traitements réguliers de la Boîte à outils RSO (excluant InSAR, limite à 30). La limite actuelle permet de s'assurer que tout le monde peut s'attendre à ce que ses produits soient livrés dans un délai raisonnable. Cette limite de 10 produits dans une seule commande peut augmenter à l'avenir.
4. Si la catégorie Interférométrie ou Étendue de la glace de lac est sélectionnée dans la Boîte à outils RSO, toutes les autres catégories ne pourront pas être sélectionnées. Pour les autres catégories, plusieurs options peuvent être combinées, mais elles ne peuvent pas être combinées avec les catégories de l'Étendue de la glace de lac ou Interférométrie.
5. Après la sélection des méthodes, des paramètres et des images RSO, la Boîte à outils RSO validera toutes les options sélectionnées et s'assurera que la demande de traitement peut être accomplie. Cela peut entraîner l'affichage d'un rapport de validation du traitement demandé. La validation pourrait signaler un AVERTISSEMENT, ce qui n'empêchera pas la Boîte à outils RSO d'exécuter la demande de traitement, mais vous informerait des informations importantes sur la demande. D'un autre côté, la validation pourrait signaler une ERREUR, ce qui empêchera la Boîte à outils RSO d'exécuter la demande. Le message suivant l'ERREUR vous indiquera comment résoudre le problème.
6. IMPORTANT: Veuillez noter que l’accès à la Boîte à outils RSO du SGDOT est réservé aux utilisateurs autorisés de RCM. Les produits dérivés de la Boîte à outils RSO sont tous assujettis au contrat de licence d’utilisateur final. À l’exception des produits qui ne représente pas l’image et qui sont liés à l’étendue des glaces de lac et à l’interférométrie RSO, tous les produits créés par la Boîte à outils RSO doivent être considérés comme des produits dérivés.
Courts tutoriels

# Formations

- [20210519_SAR_Toolbox_InSAR_Details.pdf](https://github.com/eodms-sgdot/eodms-website/files/15179661/20210519_SAR_Toolbox_InSAR_Details.pdf)
- [20210512_-_SAR_Toolbox_-Session_Francais.pdf](https://github.com/eodms-sgdot/eodms-website/files/15179662/20210512_-_SAR_Toolbox_-Session_Francais.pdf)
- [20210505_-_SAR_Toolbox_Webinar.pdf](https://github.com/eodms-sgdot/eodms-website/files/15179664/20210505_-_SAR_Toolbox_Webinar.pdf)

# Remerciements

Le Centre Canadien de cartographie et d'observation de la Terre a développé la Boîte à outils RSO pour fournir des produits dérivés sur demande par le biais du Système de gestion des données d'observation de la Terre avec le soutien financier de l'Agence spatiale canadienne dans le cadre du Plan d’utilisation appliquée des données de la MCR.