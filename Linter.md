Utilisation de **ESLint** -> [lien](https://eslint.org/)

- Pour la mise en place on a du faire : (un simple `npm install` permettra de tout récupérer)

 `npm install eslint --save-dev`

  `npx eslint --init`

- Ensuite, un fichier _.eslintrc.js_ est créé.
  - C'est dans celui-ci que l'on configure nos règles de code dans le paramètre _rules_.

- Afin de tester un fichier il faut exécuter la commande `npx eslint yourfile.js` -> en remplaçant à chaque fois le nom du fichier par celui qu'on veut tester.

- Si ce dernier à des errors et/ou des warnings à modifier alors exécuter la commande  `npx eslint yourfile.js` suivi de **`--fix`**

- Règles misent en place pour notre projet dans _.eslintrc.js_ : 

   - _quotes_ : gère si on utilise des guillemets simples ou doubles
   - _no-unused-vars_ : gère l'autorisation des variables non utilisées
   - _semi_ : gère si on finit les instructions avec des points virgules
   - _block-spacing_ : gère l'espacement entre les instructions
   - _no-multi-spaces_ : gère les espaces multiples entre les instructions
   - _eqeqeq_ : gère l'obligation d'utiliser les '===' et '!=='
   - _no-empty-function_ : gère l'autorisation de fonctions vides