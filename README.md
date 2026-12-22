# Jover — site photographe

Site vitrine de Jover, photographe à Lille (entreprises, mariages & PACS, événements professionnels).

- **En ligne :** https://cordier5943-glitch.github.io/jover-agency-/
- **Dépôt :** https://github.com/cordier5943-glitch/jover-agency-

## Contenu

| Élément | Emplacement |
|---|---|
| Page unique (HTML + CSS + JS) | `index.html` |
| Logo (180, 360, 680 px), favicon | `pics/logo-*.avif` / `.webp`, `pics/favicon-64.png`, `pics/apple-touch-icon.png` |
| Portrait noir et blanc | `pics/jover.webp` |
| Photos du site (AVIF + WebP, 3 tailles chacune) | `pics/photos/<nom>-<largeur>.avif` / `.webp` |
| Publication automatique | `.github/workflows/pages.yml` |

## Sections

1. Accueil : accroche + portrait
2. Photos authentiques : l'approche
3. Portfolio : Entreprises, Mariage & PACS, Événements professionnels
4. Zone de déplacement + bandeau feux d'artifice
5. Le jour J : Préparatifs, Cérémonie, Réception, Soirée
6. À propos
7. Vos histoires en images : galerie de 8 photos légendées
8. Tarif (environ 150 € de l'heure)
9. Contact : le formulaire prépare un e-mail dans la messagerie du visiteur (aucune donnée stockée)

## Origine des photos (disque D:)

| Fichier du site | Séance | Original |
|---|---|---|
| evenement-concert-rap (retirée de la page) | Showcase à l'Ozone | archives photos\Photo SHOW CASE\A7V06351.jpg |
| mariage-pacs-etreinte | PACS | archives photos\pax amélie\DSC01379.jpg |
| pro-famille-flamme | La famille Flamme | archives photos\famille flamme\A7V03699.jpg |
| band-feux-artifice | Festival L'Éphémère | archives photos\ephemere\vrai photo\A7V04259.jpg |
| jourj-preparatifs | Mariage, domaine Le Comte | archives photos\cheval mariage\Exportation sans titre\DSC08533 |
| jourj-ceremonie, og-partage | PACS | archives photos\pax amélie\A7V03454.jpg |
| jourj-reception | Mariage, domaine Le Comte | archives photos\cheval mariage\Exportation sans titre\DSC08502 |
| jourj-soiree | PACS | archives photos\pax amélie\A7V03549.jpg |
| galerie-braderie-fanfare | Braderie de Lille | archives photos\braderie\A7V05189.jpg |
| galerie-24h-mans-moto | 24 Heures Motos | MES VRAI PHOTOS\Exportation sans titre\DSC07279 |
| galerie-ephemere-trio | Festival L'Éphémère | archives photos\ephemere\vrai photo\DSC01570.jpg |
| galerie-concert-rouge (retirée de la page) | Showcase à l'Ozone | archives photos\Photo SHOW CASE\A7V06491.jpg |
| galerie-festival-scene | Festival des producteurs | archives photos\Lille tables et Toques\festival des producteurs\…\DSC07684 |
| galerie-atelier-velo | Ours Roux | archives photos\ours roux\PHOTOS\séléction\…\DSC08339 |
| galerie-pacs-amies | PACS | archives photos\pax amélie\DSC01338.jpg |
| galerie-ozone-etincelles (retirée de la page) | Soirée à l'Ozone | archives photos\Ozone\A7V06195.jpg |
| galerie-barbier | Barber at work | archives photos\B-lee coiffeur\barber at work\planity\A7V05002.jpg |
| galerie-guinguette | Fête années 80 | archives photos\années 80\A7V00431.jpg |
| galerie-selfie-foule (retirée de la page) | Showcase à l'Ozone | archives photos\Photo SHOW CASE\A7V06525.jpg |
| galerie-lille-beffroi | Balade à Lille | archives photos\lille avec clarisse\Exportation sans titre\DSC08447 |

Les photos du festival L'Éphémère ont été recadrées pour retirer le filigrane du client.

## Modifier le site

Demander à Claude :

> Modifie mon site (dépôt GitHub cordier5943-glitch/jover-agency-), puis envoie la mise à jour sur GitHub.
> Partie à modifier : …
> Ce que je veux : …

Chaque envoi sur la branche `main` republie le site en une à deux minutes
(GitHub → Settings → Pages → Source : **GitHub Actions** ; c'est le fichier
`.github/workflows/pages.yml` qui publie le site).

## Performance

Chaque photo existe en 3 largeurs, en AVIF (prioritaire) et en WebP (secours).
Le navigateur ne télécharge que la taille adaptée à l'écran (`<picture>` + `srcset`).
Poids total de la page après défilement complet : environ 390 Ko sur ordinateur et 740 Ko sur mobile
(contre environ 2 Mo avant optimisation).
