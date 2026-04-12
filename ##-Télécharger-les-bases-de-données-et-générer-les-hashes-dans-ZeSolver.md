### Principe général

ZeSolver s’appuie sur un dossier de bases ASTAP/HNSKY/Gaia, puis construit un index local séparé pour accélérer le blind solving. Dans l’interface, le dossier **Database** sert à stocker les fichiers source du catalogue, tandis que le dossier **Index root** sert à stocker l’index généré. Ces deux dossiers doivent être distincts : l’index ne doit pas être créé dans le dossier de base de données, ni à l’intérieur de celui-ci.  

### 1. Télécharger les bases via le GUI

Ouvrez l’onglet **Database**. Vous y trouverez un champ **Database folder**, une zone **Data sources (HNSKY/ASTAP shards)**, puis un bloc **Downloads / Téléchargements** avec les boutons **Add to queue / Ajouter à la file**, **Start all / Tout démarrer**, **Pause all / Tout mettre en pause** et **Verify hashes / Vérifier les empreintes**.  

La liste **Data sources** contient actuellement surtout des **pages sources** vers ASTAP/HNSKY et Gaia DR3. Les boutons **Open page / Ouvrir la page** et **Copy URL / Copier l’URL** servent à ouvrir ou copier ces liens. Quand on utilise **Add selected / Ajouter la sélection à la file**, ZeSolver n’ajoute réellement à la file que les entrées de type **file** ; pour les entrées de type **page**, l’URL est simplement copiée dans le presse-papiers. En clair : cette liste sert surtout de point d’entrée pratique vers les bonnes pages de téléchargement.  

Pour lancer un vrai téléchargement depuis le GUI, collez une ou plusieurs **URL directes de fichiers** dans la zone prévue, à raison d’une URL par ligne, puis cliquez sur **Add to queue** et ensuite sur **Start all**. ZeSolver télécharge les fichiers par HTTP, affiche la progression dans un tableau, et permet de mettre l’ensemble en pause avec **Pause all**. En cas d’arrêt, le téléchargement laisse un fichier partiel `.part`, ce qui permet une reprise ou un redémarrage propre par la suite.  

### 2. Vérification des empreintes

Pendant le téléchargement, ZeSolver calcule une empreinte **SHA256** du fichier et écrit un petit fichier annexe `.sha256` à côté du fichier téléchargé. Le bouton **Verify hashes / Vérifier les empreintes** relit les fichiers présents et recalcule leur SHA256. En revanche, l’état **verified / vérifié** n’est affiché que si une empreinte attendue était fournie au moment de l’ajout dans la file. Sans empreinte attendue, le fichier est considéré comme **done / terminé**, mais pas comme **verified**.  

### 3. Organiser le dossier de base de données

Une fois les fichiers téléchargés, placez ou décompressez les shards du catalogue dans votre dossier **Database folder**. ZeSolver détecte ensuite les familles présentes à partir des noms de fichiers compatibles. Les familles actuellement reconnues sont notamment **d05**, **d20**, **d50**, **d80**, **v50** et **g05**. Elles correspondent aux variantes Gaia/HNSKY supportées par le lecteur interne.  

### 4. Générer l’index et les hashes

Allez ensuite dans l’onglet **Settings**. Renseignez :

* **ASTAP database** : le dossier contenant les fichiers de catalogue
* **Index root** : le dossier de sortie de l’index
* éventuellement **Max magnitude**, **Max stars** et **Max quads** selon votre besoin

Le GUI propose aussi plusieurs choix de stockage :

* **Quad storage** : `.npz (compressed)`, `.npz (store-only ZIP)` ou `quads_<L>/ hashes.npy (mmap)`
* **Tile compression** : `NPZ compressed` ou `NPZ uncompressed`  

Quand vous cliquez sur **Build index**, ZeSolver lance la conversion des tuiles du catalogue vers son index interne. Cette étape écrit d’abord un `manifest.json` contenant les paramètres de construction, le `db_root`, le `mag_cap`, le `max_stars`, la liste des niveaux et les tuiles générées. Ensuite, ZeSolver construit les tables de hashes de quads pour les niveaux **L**, **M** et **S**. Le message de l’interface précise que cette opération peut prendre plusieurs minutes.  

### 5. Ce qui est créé sur disque

Après génération, le dossier **Index root** contient l’index exploitable par le solveur. Concrètement, ZeSolver écrit un manifeste d’index et des données de tuiles, puis des tables de quads/hashes selon le format choisi. Le format “classique” de l’index construit par le GUI repose sur un manifeste avec niveaux **L/M/S** et des tables de quads associées. 

Le projet contient aussi un second format d’index blind plus récent, fondé sur des buckets, qui écrit un `manifest.npz`, des tableaux `quad_tile_ids.npy`, `quad_quantized.npy`, `quad_catalog_coords.npy` et un dossier `buckets/`. Ce format existe dans le code, mais la notice utilisateur du GUI peut rester centrée sur le bouton **Build index**, qui passe aujourd’hui par la construction de l’index ASTAP converti.  

### 6. Conseils pratiques

Pour un petit champ, ZeSolver affiche d’ailleurs une recommandation allant dans le sens des bases **Gaia DR3**, plus profondes. 

Conservez toujours :

* le dossier **Database** pour les fichiers source téléchargés
* le dossier **Index root** pour l’index généré

Ne mélangez pas les deux. Cette séparation évite les erreurs de reconstruction et permet à ZeSolver de détecter proprement les nouvelles familles de catalogues à indexer.  

### 7. Résumé rapide

1. Choisir un **Database folder**.
2. Télécharger les fichiers depuis l’onglet **Database** ou via les pages sources proposées.
3. Vérifier les empreintes si vous disposez des SHA256 attendus.
4. Définir un **Index root** séparé.
5. Ouvrir **Settings** puis cliquer sur **Build index**.
6. Attendre la création du manifeste, des tuiles et des tables de hashes.  

Je peux aussi te la décliner en version plus courte pour le README GitHub, ou en version plus “pas à pas” pour des utilisateurs débutants.
