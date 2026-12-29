# Portfolio

Portfolio statique de Bastien Bonora, avec un terminal interactif et des viewers pour le blog et la documentation.

## Documentation mutualisée

`Fracorbas-Docs` est la source unique des documents et des articles. Les viewers lisent Bastodoc en direct, puis utilisent `src/JSON/docs.json` et `src/JSON/articles.json` comme secours hors ligne.

Ces deux fichiers JSON sont générés : ne les modifiez pas à la main. Placez `Fracorbas-Docs`, `portfolio` et `gopher` dans le même dossier parent, puis lancez depuis `Fracorbas-Docs` :

```bash
npm ci
npm run sync:documentation
```

Le générateur réutilise les parseurs de `src/javascript/blogFeed.js` et `src/javascript/docsFeed.js`. Toute évolution de leur format doit donc être faite dans ces fichiers avant de relancer la synchronisation. La commande ne committe et ne pousse rien : relisez les diffs des trois dépôts avant publication.
