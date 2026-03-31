# CLAUDE.md — Les Travaux de l'Iton V2

## Description
Maquette one-page premium pour l'entreprise de terrassement "Les Travaux de l'Iton" (Cyrille Fichou, fondée 2004, Saint-Ouen-sur-Iton, Orne, Normandie).

## Stack technique
- HTML/CSS/JS pur — aucun framework, aucun build
- Google Fonts : Syne (titres) + DM Sans (corps)
- IntersectionObserver pour animations reveal
- OpenStreetMap iframe pour la carte

## Fichiers principaux
- `index.html` — fichier unique auto-contenu (CSS + JS inline)

## Décisions importantes
- Palette ambre désaturée (#D97706) sur fond off-white (#FDFBF7)
- Hero split-screen 55/45 asymétrique, fond sombre, image réelle du site
- Bento grid asymétrique pour les services (1.6fr / 1fr)
- Double-bezel sur la carte about
- About section sur fond sombre (#111110)
- Formulaire statique sans backend
- Images via picsum.photos/seed/... (sauf hero et logo qui utilisent les vraies URLs)
