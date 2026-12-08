# État du projet — Minigo

Dernière vérification : **2026-12-08** (revue d'alignement ; `./test-all.sh` du 2026-12-07 15:44, 46 verts / 4 rouges ; faits Git relevés le 2026-12-08). Décisions : `../lowtech-dev-method/DECISIONS.md` (D13 : registre unique). Cap : `../lowtech-dev-method/plans/drafts/P-cap-decembre-2026.md`.

Rôle : couche 5 : module moteur de la coque (Pagefind, vues premium).

## Faits vérifiés

- Branche `master`, dernier commit `62564fe` (2026-12-04), à jour avec le distant, arbre propre.
- Tags : `pre-nettoyage`, `v0.5.0`. `contract/api.json` présent ; `data/lowdit/modules/minigo.yaml` présent.

## Contrôles exécutés (2026-12-07, `./test-all.sh`)

- Verts : build `exampleSite` développement et production ; `check-public-api` (9 partials, 7 clés) ; `check-coque` (13 pages avec coque).
- Budget CSS : 59 Ko pour un plafond de 64 (4 feuilles).
- Banc de cascade : 63 écarts sur 12 pages. Frontières : 3 (F3 3).

## Non exécuté ou non vérifié

- `./test-all.sh --render` (ui-check, rendu servi) ; lecteur d'écran et utilisateurs ; CI distante (GitHub Actions).

## Écarts connus

- Aucun écart propre relevé ; les rouges de l'univers ne le concernent pas.

## Prochaine étape (cap)

Après R2 : le contrat module (K7) passe par repogo comme référence (R4), puis un module à la fois.
