# Électricien Julien — Landing page

Page de présentation des services d'un électricien, conçue pour rendre les prestations facilement accessibles et faciliter la prise de contact depuis un ordinateur ou un téléphone.

## Démonstration

[Voir le site en ligne](https://landing-page-elec.vercel.app/)

## Prérequis et installation

- Git
- Node.js 22.12+ (ou une autre version compatible avec Vite 7)
- npm

```bash
git clone https://github.com/Matoky18/Landing-page-elec.git
cd Landing-page-elec
npm ci
npm run dev
```

Ouvrir l'adresse locale affichée par Vite dans le terminal.

Pour générer puis prévisualiser la version de production localement :

```bash
npm run build
npm run preview
```

## Utilisation

- Consulter les prestations de dépannage, d'installation et de mise en sécurité électrique.
- Découvrir les étapes du pré-diagnostic et les informations de contact.
- Parcourir les sections animées au défilement.
- Utiliser les boutons de contact : le composant ouvre le composeur téléphonique sur mobile ou WhatsApp sur ordinateur.

## Technologies utilisées

- React 19 — interfaces et composants réutilisables.
- JavaScript et CSS — interactions, styles et responsive design.
- GSAP et ScrollTrigger — animations d'entrée et au défilement.
- Intersection Observer — gestion de la visibilité du bouton de contact flottant.
- Vite — développement et compilation.
- Boxicons — icônes.

## Structure du projet

| Fichier ou dossier | Rôle |
| --- | --- |
| `src/App.jsx` | Assemblage des sections de la page |
| `src/Pages/Hello/` | Accueil et bouton de contact flottant |
| `src/Pages/diagnostic/` | Présentation du pré-diagnostic |
| `src/Pages/Services/` | Cartes des prestations |
| `src/Pages/FastService/` | Section d'appel à l'action |
| `src/Pages/Footer/` | Informations de contact et pied de page |
| `src/components/` | Boutons, cartes et bandeaux animés réutilisables |
| `src/assets/` | Ressources visuelles |

## Statut et limites actuelles

Ce dépôt contient uniquement une application frontend. Les boutons de contact utilisent des liens externes vers le téléphone ou WhatsApp ; aucun backend, système de réservation ni traitement de demande de devis n'est intégré.

Avant une utilisation commerciale, il convient de vérifier la cohérence des coordonnées de contact entre les différentes sections, ainsi que les informations et affirmations affichées.

## Licence

Aucune licence open source n'est actuellement déclarée dans ce dépôt.
