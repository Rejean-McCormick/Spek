# Spek — Reprise production multilingue (28 novembre 2026)

## Reprise obligatoire / Required starting point

Avant de proposer du code, lire la fiche C0 de reprise de la production multilingue, puis les points d'entrée propriétaires ci-dessous. Rechercher les recettes, registres, profils, adaptateurs et preuves existants; exécuter le parcours natif pertinent sur une copie privée; ne modifier que la lacune démontrée. Ne pas recréer un moteur, une bibliothèque de templates, un lexique ou un orchestrateur. Distinguer existence, exécution technique, fidélité sémantique, qualification linguistique et autorisation de publication. Les résultats datés ne prouvent pas l'état du checkout courant. Les contrats propriétaires restent applicables; ne pas ajouter de verrouillage de versions/empreintes ou de validation exhaustive au développement quotidien.

C0 (coordination, pas autorité runtime) : `C:\mycode\kOA_Digital_Ecosystem\kOA_Digital_Ecosystem\docs\2-Technical-Reference\40-integration\multilingual\RESUME_PRODUCTION_2026-11-28.md`.

## Point d'entrée impératif : registre d'abord

- `docs/POINT_ENTREE_REGISTRES_SPEK.md` et `scripts/orchestrer_registre_spek.py` (`inspect`, `scaffold`, `check`, `build`). Inspecter avant de choisir un template ou d'écrire une page. Le contrôle ne choisit pas les faits et n'approuve pas une affectation.
- `template_library/wiki/composition-registry.json` et `template_library/wiki/compositions/*.json` : 19 recettes de sections/layouts issues d'Arketype. `template_library/wiki/kristal-ai-proposals.json` : 127 propositions par Kristal. `template_library/wiki/kristal-structure-reviews.json` : 5 revues approfondies. `template_library/wiki/specialized-template-designs.json` : 19 layouts spécialisés (plus 8 historiques). `template_library/wiki/kristal-assignments.json` : aucune affectation approuvée dans le snapshot. Les nombres sont observations datées, pas des quotas.
- Catalogues visuels dans `template_library/wiki/` : `CATALOGUE_127_COMPOSITIONS_IA.html`, `CATALOGUE_COMPOSITIONS_IA.html`, `CATALOGUE_REVUE_STRUCTURELLE_127.html`.
- `template_library/rhetorical/templates/` : 62 modèles récursifs, distincts des layouts. `docs/COMPOSITION_RECURSIVE_VNEXT/README.md`. Déclarer explicitement la liaison revue/section/layout → instance rhétorique → feuilles/assertions → CommunicationRequests et résultats. Ne pas substituer un assemblage ad hoc aux recettes.
- `scripts/piloter_agriculture_registres.py` (`doctor`, `requirements`, `preview`, `check`, `build` selon l'aide locale), `scripts/pont_gf_wordbench_agriculture.py`, `scripts/pont_dik_semantik.py`, `scripts/realiser_composition_semantik.py`, `scripts/construire_pages_kristals.py`. Réutiliser ces points d'entrée; `preview-structure` n'est pas GF.

## Reprise Agriculture (28 novembre)

La revue spécialisée `arketype-modele-multiplexe` / ARK-09 prévoit `soil` et `crop` → `agroecosystem-network`, `inputs` → `inputs-practices-matrix`, `practices` → `practice-interface-map`, `yield` → `evidence-constraint-matrix`, `cross` → `relation-network`. Ne pas confondre avec la recette générique ou le glossaire historique.

Le résultat cumulatif privé contient 96 KA (41 relations, 55 définitions) et 192 réalisations FR/EN GF/RGL, 34 groupes Spek. Un article par langue (six sections, 20 paragraphes et introduction) a été produit via le moteur récursif avec trois variantes privées de templates, **sans passage complet par l'orchestrateur de registre ni les layouts spécialisés**. Ne pas installer ces variantes par défaut. Examiner en priorité `inspect`/`scaffold` et les liaisons existantes; résoudre les six slots `limits` avec preuves, non par invention; utiliser `check` puis `build` selon les contrats natifs. Examiner les mécanismes rhétoriques de coordination, reprises et transitions avant d'en créer.

Archives de travail privées : `Agriculture_96_RESULTATS.zip` (`resultats/report.json`), `Agriculture_Article_96_FR_EN_candidat.zip` (`produits/report.json`, `composition.json`, `Composer-Article.py`). Les preuves originales restent hors Git; aucun article ni résultat privé n'est inclus dans cette mise à jour. L'article est `private_not_approved`, pas un produit publiable. Les textes comportent encore des défauts de naturalité/portée; ponctuation et ordre éditorial ne prouvent pas une qualification.
