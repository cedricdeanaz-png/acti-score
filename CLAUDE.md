# Acti Score

- **Objet** : challenge pédagogique sur l'équilibre énergétique : dépenses (métabolique et physique), apports caloriques, bilan de la semaine. Application pédagogique, non médicale, dans le cadre de la thématique santé AEFE 2026-2027 (sous-groupe du GT 5).
- **Deux modes, choisis dès l'accueil** : mode personnel (l'élève saisit son profil, réel ou inventé, ou choisit l'un des 8 profils fictifs C2/C3 de la fiche de Patricia, puis note sa semaine) et mode personnages (6 élèves fictifs de 14 ans, semaine préremplie, l'élève teste des changements et explique le bilan).
- **Public** : élèves des établissements AEFE ; d'abord au LFAdN.
- **État** : en ligne (GitHub Pages). Données dans le navigateur (localStorage, clé `acti-score-v4`, reprise automatique de `acti-score-v3`). Envoi des bilans vers Grist (grist.numerique.gouv.fr, table `Bilans`) par la clé d'un formulaire publié (`GRIST_FORM_URL`). Personnages et profils fictifs : bilan complet avec la zone. Profil saisi par l'élève : rien ne part tant que `ENVOI_ELEVES` vaut `false` ; à `true`, seulement le mois, la zone, la tranche d'âge, les jours remplis et les minutes d'activité. À n'activer qu'après l'accord du groupe santé et du DPO. Le pseudo ne quitte jamais l'appareil ; l'établissement n'est plus demandé.
- **Calcul de la dépense au repos** : équation de Schofield (OMS/FAO) avant 18 ans, Mifflin-St Jeor à partir de 18 ans (fonction `bmrOf`). Choix à faire valider par le sous-groupe du GT 5.
- **Fichiers** : `index.html` (application complète, un seul fichier). Les blocs à modifier sont signalés dans le code : `PERSONNAGES` (semaines des personnages), `PROFILS_FICTIFS` (profils C2/C3), `AEFE_PAYS_ZONE` et `AEFE_LISTE` (zones et établissements, relevés sur aefe.gouv.fr le 16/12/2026).
- **À valider** : tailles et poids des personnages ; zone de Monaco (absent des menus) ; rattachement de Malte, Sri Lanka, Luxembourg, Suisse, Arménie.
- **Charte** : voir le dépôt eps-zese/outil-charte (README et charte-artefacts-eps-aefe.md).
- **Après toute modification** : vérifier la page en ligne et tenir à jour la ligne correspondante du catalogue (dépôt cedricdeanaz-png/cedricdeanaz-png, README.md).
