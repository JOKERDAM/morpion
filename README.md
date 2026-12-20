# Morpion

Application Nuxt autonome, extraite du portfolio de Harland Lebouama.

## Mise en ligne immédiate

Publier le contenu de `site-statique` à la racine d’un hébergement statique. Ce dossier contient le site généré.

## Démarrage

Avec Node.js 22 installé, lancer dans ce dossier

~~~sh
npm install
npm run dev
~~~

## Régénération

Après modification du code, lancer

~~~sh
npm run generate
~~~

Remplacer ensuite le contenu de `site-statique` par celui de `.output/public`.

Pour un serveur Node.js, lancer `npm run build` puis `node .output/server/index.mjs`.

Les icônes Font Awesome, si utilisées, sont chargées depuis un CDN.