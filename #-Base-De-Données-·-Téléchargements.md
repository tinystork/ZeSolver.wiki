Voici ta page prête pour le **wiki**, avec un en-tête ASCII (centré, compatible Markdown) et la mise en forme conforme à ce que GitHub rendra correctement :

---

```markdown
<div align="center">
</pre></code>
  _______ __ _   __      _                                               _   
 |__   __/_/| | /_/     | |                                             | |  
    | |  ___| | ___  ___| |__   __ _ _ __ __ _  ___ _ __ ___   ___ _ __ | |_ 
    | | / _ \ |/ _ \/ __| '_ \ / _` | '__/ _` |/ _ \ '_ ` _ \ / _ \ '_ \| __|
    | ||  __/ |  __/ (__| | | | (_| | | | (_| |  __/ | | | | |  __/ | | | |_ 
    |_| \___|_|\___|\___|_| |_|\__,_|_|  \__, |\___|_| |_| |_|\___|_| |_|\__|
                                          __/ |                              
                                         |___/                               
</code></pre>

# Base De Données · Téléchargements

Cette page permet de configurer le dossier **`database/`**, de parcourir des sources de données (HNSKY/ASTAP et **Gaia DR3**), et d’alimenter une file de téléchargements pour constituer votre base locale.
L’index “Python” reste séparé et se construit ensuite depuis l’onglet **Réglages**.

---

## 🎯 Objectif

Disposer localement des **tuiles/catalogues (entrée)**, puis construire un **index Python (sortie)** pour le blind solver.

**Contraintes :**

* Aucune exécution de binaire ASTAP ou Astrometry.net — tout est **pur Python**.
* Le dossier `database/` doit rester **distinct** du dossier `index/`.

---

## ⚙️ Pré-requis

1. Choisir un **Dossier database** en haut de l’onglet (chemin enregistré dans `~/.zesolver_settings.json`).
2. Le **dossier d’index** sera choisi plus tard depuis l’onglet *Réglages* et doit être différent de `database/`.

---

## 🌌 Sources de données (HNSKY / ASTAP / Gaia DR3)

La liste affiche des **entrées sources** de deux types :

### • Directory / Page

Une page de liste (ex. SourceForge ou ESA Bulk).
Exemples :

* ASTAP (HNSKY) → [https://sourceforge.net/projects/hnsky/files/star_databases/ASTAP/](https://sourceforge.net/projects/hnsky/files/star_databases/ASTAP/)
* Gaia DR3 (ESA bulk) → [http://cdn.gea.esac.esa.int/Gaia/gdr3/](http://cdn.gea.esac.esa.int/Gaia/gdr3/)
  Sous-répertoires : `gaia_source/`, `xp_continuous_mean_spectrum/`, `xp_sampled_mean_spectrum/`, etc.

### • File

Un fichier direct téléchargeable (rare dans la liste initiale ; utilisé pour ajouter des URLs précises).

**Astuce instruments à petit champ (ex. C14)**
→ privilégiez **Gaia DR3 `gaia_source/`** (plus profond) pour le blind solve.
Les spectres (`xp_*`) ne sont pas nécessaires au WCS.

---

## 🧰 Actions sous la liste

* **Ajouter la sélection à la file**

  * Si *file* : ajoute l’URL directement dans la file.
  * Si *directory/page* : copie l’URL dans le presse-papier et journalise un rappel.

* **Ouvrir la page** : ouvre le navigateur à l’URL sélectionnée.

* **Copier l’URL** : met le lien dans le presse-papier (utile pour `wget` / `aria2`).

### Pourquoi les “directory/page” ne remplissent pas la file automatiquement ?

Les dépôts (SourceForge/ESA) contiennent des listings **massifs** et variables.
Par sécurité, l’application ne *crawl* pas : elle aide à ouvrir et copier le lien.
Pour télécharger, collez ensuite des URLs concrètes dans la zone **URLs**.

---

## ⬇️ Téléchargements

### Zone URLs

Collez une ou plusieurs URLs (une par ligne).
Exemple : un shard / tuile ou un sous-ensemble DR3.
Cliquez **“Ajouter à la file”** pour créer les entrées.

### Tableau de la file

* **Colonnes** : File · Size · Progress · Status
* **États** : `queued → running → done/verified` ou `failed`

**Boutons :**

* **Tout démarrer** : lance les téléchargements séquentiels
* **Tout mettre en pause** : stoppe proprement (`.part` conservé)
* **Vérifier les empreintes** : compare les SHA256 disponibles

---

## ⚖️ Empreintes SHA

* Si une empreinte attendue est connue, l’état passe à **verified**.
* Sinon : **done** ou **failed** selon le résultat.
* Les entrées *directory/page* n’ont pas d’empreinte par défaut.

---

## ⚠️ Limites actuelles

* Pas d’exploration automatique des répertoires distants (sécurité).
* Pause → “.part” conservé ; reprise dépend du serveur.

---

## 🔄 Flux recommandé (ex. C14 · petit champ)

### 1️⃣ Base (data)

* Ouvrez **Gaia DR3 `gaia_source/`** (ESA bulk).
* Repérez les fichiers HEALPix couvrant votre zone d’intérêt.
* Copiez quelques URLs et collez-les dans **URLs**.
* Cliquez **Ajouter à la file** puis **Tout démarrer**.

### 2️⃣ Index (sortie)

* Onglet **Réglages** :

  * Choisissez un **dossier d’index** distinct de `database/`.
  * Réglez *Magnitude max* / *Quads max* selon le FOV.
  * Cliquez **Construire l’index**.

### 3️⃣ Vérification

* L’index crée :
  `index/manifest.json`
  `index/hash_tables/quads_{L,M,S}.npz`
* Les chemins sont normalisés en POSIX.

### 4️⃣ Blind solve

Lancez le blind solve avec le dossier d’index.
→ 100 % Python ; aucun binaire externe requis.

---

## 🧭 Conseils / Dépannage

* **“Ajouter la sélection à la file” ne remplit rien** :
  normal, la sélection est un *directory/page*. Copiez l’URL manuellement.

* **“Dossier database requis”** :
  choisissez un dossier différent de l’index.

* **Téléchargements lents / volumineux** :
  testez avec quelques fichiers HEALPix avant d’étendre.

* **Téléchargement externe** (bulk) :

  ```bash
  wget --recursive --no-parent http://cdn.gea.esac.esa.int/Gaia/gdr3/gaia_source/
  ```

* **Empreintes SHA** :
  la vérification fonctionne si une somme connue est fournie.

---

## 🧩 Conformité projet

* Aucun appel à des binaires tiers ; pipeline d’index 100 % Python.
* Séparation stricte : `database/` (entrée) · `index/` (sortie).
* Chemins manifest en POSIX, normalisés à la lecture.

---

## 🚧 À venir

* Bouton **“Copier la commande wget/aria2”** automatique.
* Mini *crawler* distant pour cocher et ajouter des entrées précises à la file.


