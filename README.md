# Le Village des Cadeaux 🎄

Ma liste de Noël en pixel art : un petit village enneigé où chaque maison cache un cadeau.

- Clique sur une maison pour voir le cadeau, son prix et le lien.
- Les ❤ coups de cœur ont une guirlande et un cœur sur le toit.
- 9 secrets sont cachés dans le village… 🥚

## Lancer en local

```bash
python3 -m http.server 5178
```

Puis ouvrir http://localhost:5178 (ajouter `?intro=1` pour revoir l'intro).

## Modifier la liste

Tout est dans le tableau `GIFTS` en haut du script de `index.html`, et les photos dans `img/`.
