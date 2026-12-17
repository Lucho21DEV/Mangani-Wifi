# Mangani WiFi-Zone : page de connexion hotspot

Refonte de la page de connexion du WiFi payant de mon point d'accès, sur un routeur MikroTik (hotspot).
Les clients saisissent le code acheté au comptoir pour naviguer.

## Avant / après

| Avant | Après |
|---|---|
| ![Ancienne page](captures/avant.jpg) | ![Nouvelle page](captures/apres.jpg) |

## Ce que fait la page
- Formulaire de connexion (utilisateur et mot de passe), compatible avec le hotspot MikroTik.
- Mot de passe chiffré en MD5 (méthode CHAP) avant l'envoi au routeur.
- Affichage des 4 forfaits sous forme de tuiles qui tournent doucement ; un clic sélectionne un forfait.
- Pages secondaires dans le même style : connecté, déconnecté, état de la session, erreur.
- Messages d'erreur traduits en français.
- Adaptée au téléphone, sans aucune ressource externe : elle s'affiche avant la connexion à Internet.

## Technologies
HTML, CSS (variables, grille, animations `transform` et `opacity`), JavaScript simple. Aucune bibliothèque.

## Structure
```
hotspot/
├── login.html    page de connexion
├── style.css     style commun à toutes les pages
├── alogin.html   page affichée juste après la connexion
├── status.html   état de la session
├── logout.html   page de déconnexion
├── error.html    page d'erreur
├── radvert.html  page de publicité
├── errors.txt    messages d'erreur en français
└── md5.js        fichier fourni par MikroTik (chiffrement du mot de passe)
```
Les lignes du type `$(...)` sont des variables remplacées par le routeur : elles s'affichent telles quelles si on ouvre les fichiers directement dans un navigateur.

## Installation
1. Sauvegarder les anciens fichiers du dossier `hotspot` du routeur.
2. Envoyer les fichiers ci-dessus dans le dossier `hotspot` du routeur (WinBox ou FTP).
3. Tester avec un téléphone : mauvais code, puis bon code.

## Ce que j'ai appris
À compléter avec tes propres mots (par exemple : séparer HTML et CSS, les variables CSS, ce qu'est un portail captif, comment le routeur remplace les `$(...)`).

## Transparence
La maquette et une partie du code ont été réalisées avec l'aide de l'IA (Claude). J'ai relu et testé le code, et je peux expliquer son fonctionnement.

## Auteur
[Lucho21DEV] : (https://github.com/Lucho21DEV)
