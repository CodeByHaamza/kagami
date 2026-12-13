## Ce que ça change

<!-- Décris brièvement l'ajout ou la correction apportée (technique, effet, geste, pack, moteur). -->

## Pourquoi

<!-- Contexte ou issue liée (ex. Fixes #123). -->

## Comment vérifier

<!-- Commandes exécutées ou étapes au banc de rejeu (`?banc`) / à la caméra. -->

## Checklist

- [ ] `npm test`, `npm run lint` et `npm run typecheck` passent
- [ ] `src/moteur/` n'importe rien depuis `src/packs/`
- [ ] Le code (identifiants, fonctions, commentaires) est en français et les clés `i18n/fr.ts` et `i18n/en.ts` sont synchronisées
- [ ] Les versions ajoutées dans `package.json` sont épinglées (sans `^`)
- [ ] Aucun asset tiré directement d'une œuvre protégée n'a été ajouté
- [ ] [CONTRIBUTING.md](../CONTRIBUTING.md) a été suivi
