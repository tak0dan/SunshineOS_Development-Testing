[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# Sunshine OS — Développement, tests et audit

Ce dépôt contient les artefacts de tests de développement de Sunshine OS : rapports d'audit,
résultats de tests en VM live, journaux, captures d'écran, idées de tests et le prototype du
**Sunshine Evolution Engine**.

Les changements de code sont publiés dans leurs propres dépôts :
- `tak0dan/SunshineOS` — construction de l'OS, outils et source de configuration
- `tak0dan/sunshineos-site` — site web (y compris la galerie des versions)

## Contenu

- `reports/source-audit.md` — audit en lecture seule du code source du dépôt de l'OS et du site (constats avec preuves fichier:ligne).
- `reports/live-test-plan.md` — plan de vérification pas à pas en VM live et résultats.
- `reports/update-hang-investigation.md` — pourquoi `sunshine-update` semble se bloquer sur « Apps you chose », et pourquoi la nouvelle animation n'a pas été livrée.
- `reports/evolution-engine-breakfix-cycle.md` — 11 vrais cycles de panne et de correction trouvés par les tests et la VM live, chacun avec un test de régression.
- `evolution-engine/` — moteur de migration vers un état souhaité qui fait converger à la fois l'ancien Sunshine OS et Arch pur vers le Sunshine OS actuel avec une seule implémentation.
- `logs/download/` — journaux de téléchargement d'ISO (curl + aria2).
- `evidence/screenshots/` — captures de GRUB, du démarrage, de SDDM, de l'application Welcome et du terminal depuis la VM d'audit.

## ISO de test en publication continue

`iso-rolling/` compose une ISO de Sunshine OS dans Docker à partir des sources de développement les plus récentes et teste son démarrage sous QEMU. Le canal de test stable est
`docker/` dans le dépôt SunshineOS.

## Sunshine Evolution Engine

À lancer depuis `evolution-engine/` :

```
python3 -m unittest discover -s tests -v   # 317 tests
python3 src/engine.py --root fixtures/clean-arch --plan
python3 src/engine.py --root / --check
python3 src/engine.py --root / --apply --dry-run \
  --state-root /tmp/eve-state --decide desktop-profile=hyprland
```

Cinq principes, documentés dans `evolution-engine/docs/ARCHITECTURE.md` :

1. **Convergence vers l'état souhaité** — la machine est comparée à une cible déclarative ; seul le delta est appliqué.
2. **Découverte des capacités** — les faits sont observés avec une confiance explicite, et une faible confiance n'autorise jamais un travail destructif.
3. **Composants évolutifs** — chaque composant déclare son schéma, son cycle de vie et ses dépendances et est planifié indépendamment.
4. **Plans de transformation déclaratifs** — des opérations typées forment un DAG de dépendances avec des points de contrôle et des marqueurs d'idempotence.
5. **Préservation d'Arch en amont** — les paquets étrangers et la configuration de l'utilisateur ne sont jamais remplacés silencieusement.

Documentation supplémentaire : `docs/SECURITY.md` (modèle de confiance/privilèges/menaces) et
`docs/TESTING.md` (jeux de données et stratégie de test).

Résultat actuel : les trois jeux de données et la VM live terminent un essai à blanc complet
avec zéro opération en échec. Voir `reports/evolution-engine-breakfix-cycle.md`.

## VM d'audit

- Nom : `SunshineOS-Audit`, interface graphique visible dans VirtualBox.
- ISO : `SunshineOS_13.4.7.1.6_Release_2026-11-19.iso`, SHA-256 `fca813a623eada74a2f15ff5295082c87eae37fd014016c1c6f90bd01d453a97`.
- Contrôle : NAT SSH `127.0.0.1:2222`, VNC `127.0.0.1:5901` (mot de passe dans le README anglais), TCP série `55123`, guest control de VirtualBox.
- Identifiants : utilisateur `sunshine`, mot de passe dans le README anglais (aussi pour sudo). Guest control doit s'exécuter en tant que `sunshine` ; la connexion `root` via guest control n'est pas disponible.
- Exemple de guest control :

```
VBoxManage guestcontrol SunshineOS-Audit run --username sunshine --password PASSWORD \
  --exe /bin/bash -- -c 'echo PASSWORD | sudo -S -p "" pacman -Q | wc -l'
```

- Les outils sont livrés par une publication signée via `sunshine-toolsync` ; pousser seulement les sources ne met pas à jour les outils installés. Version des outils installés à la fin de ce cycle : `2026.11.20.4`.
