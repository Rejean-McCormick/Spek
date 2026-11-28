# Correctif des compositions complémentaires

À extraire à la racine du dépôt Spek. Remplace seulement scripts/orchestrer_registre_spek.py, à partir du snapshot fourni. Aucun registre, template, contrat ou moteur de rendu modifié.

Le correctif accepte les sections de toutes les recettes explicitement déclarées, dans leur ordre. Pour les dix propositions comportant des sections homonymes, le scaffold utilise composition_id:section_id uniquement pour les collisions. Le détail inspect expose composition_id, section_id et bridge_section_id. Les cinq scaffolds de revue approfondie ne changent pas.

16 tests natifs existants exécutés localement ; inspection et scaffolding des 127 propositions sur le registre réel, 568 sections de recettes. Aucune sélection de faits ni build intégré. Le contrôle de migration v8/v11 reste intact.
