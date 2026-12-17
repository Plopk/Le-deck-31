# Contrôle qualité
Statuts : réussi uniquement si exécuté ; échec si assertion échoue ; non exécuté sinon. Un test injectant HTML ne valide ni navigation réelle, ni cache, ni persistance.
## Exécution locale 17 décembre 2026
- Bêta 32 : node test-rules.cjs réussi ; node test.mjs réussi (127 matrices).
- Nouveau workflow et tests HTTP Chromium/WebKit : non exécutés dans GitHub Actions.
## Critères permanents
Navigation réelle HTTP, ressources sans 404, aucune exception JS, trois catégories, huit palettes, création et consultation, XP et suppression, rechargement et migration sans perte, cache service worker et hors ligne, cibles tactiles, boutons séparés et texte non tronqué, carte sans collision CB/ornements, révélation jusqu'au toucher, animations et audio déclenchés, shaders réellement compilés. Captures avant/après sur mêmes données et viewport, traces en cas d'échec. Les tests initiaux ne couvrent qu'une partie de ces critères ; compléter avant validation stable. WebKit Linux ne remplace pas Safari iPhone réel ; qualité sonore et artistique nécessitent validation humaine. Ne pas transformer les anomalies de bêta 32 en attentes validées.
