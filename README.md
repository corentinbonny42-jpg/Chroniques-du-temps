# Chroniques du Temps — Ordre de Chevalerie

Tracker d'habitudes et de quêtes gamifié en RPG médiéval, conçu pour tourner sans serveur sur **GitHub Pages** (HTML, Tailwind CSS, FontAwesome, JavaScript vanilla et sauvegarde locale `localStorage`). Voir l'aperçu du rendu du tracker médiéval d'habitudes ci-dessous.

<p align="center">
  <img src="images/preview.png" alt="Aperçu de Chroniques du Temps — onglet Royaume" width="800">.
</p>

## Fonctionnalités

- **Quêtes & Habitudes** : quotidiennes, hebdomadaires, mensuelles et hauts faits (avec création de quêtes personnalisées et réinitialisation calendaire).
- **Combat de Boss** : menaces, fléaux et calamités qui encaissent des dégâts à chaque validation de quête.
- **Progression & Ordres de Mission** : montée de niveaux, titres (de *Troubadour* à *Légende Vivante*), protection de l'affichage EXP et parchemins empilables avec bouton **Sceller**.
- **Panoplie, Arsenal & Bazar** : équipements liés aux 4 attributs (*Force*, *Défense*, *Sagesse*, *Endurance*) avec infobulles de bonus/malus au survol.
- **Royaume** : habitation centrale (avatar du héros) entourée de 4 bâtiments améliorables (*Eau*, *Divertissement*, *Familier*, *Monument*) sur 8 paliers (`x2` à `x8`) avec visuels dans `images/royaume/`.
- **Succès & Distinctions** : succès classiques, compteur culturel, tableau de chasse et succès secret permanent **Idiot du roi** (sagesse totale ≤ -30).
- **Sauvegarde JSON** : export et import manuel depuis la modale *Sauvegarde*.

## Lancer le projet

- **En ligne** : ouvrir la page GitHub Pages du dépôt.
- **En local** : ouvrir `index.html` dans un navigateur moderne (ou servir le dossier via un petit serveur HTTP local).

## Données & confidentialité

Toute la progression est stockée localement dans le navigateur (`localStorage`, clé `quest_knights_save`). Aucun compte ni serveur externe n'est requis. Pense à **exporter ta sauvegarde JSON** avant une mise à jour majeure ou un changement de navigateur.

## Retours & bugs

Tu as rencontré un blocage, un calcul étrange ou un souci d'affichage ? Ouvre un ticket via [GitHub Issues](https://github.com/corentinbonny42-jpg/Chroniques-du-temps/issues/new/choose).
