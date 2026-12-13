# Clother Trust — landing page immersive

Site vitrine et boutique d'une marque de vêtements streetwear chrétienne née à Abidjan.
Thème sombre, scène 3D interactive, scrollytelling, collection en défilement horizontal, panier et commande via WhatsApp.

## Lancer le projet

```bash
npm install
npm run dev      # développement
npm run build    # produit dist/index.html (fichier unique, images et 3D incluses)
```

## Ce que vous devez personnaliser

| Quoi | Où |
| --- | --- |
| **Lien WhatsApp** (prioritaire) | `src/config/site.ts` → `whatsapp.link` (lien complet) ou `whatsapp.number` (numéro seul, format international) |
| Réseaux sociaux, nom de la collection, crédit du développeur | `src/config/site.ts` |
| Produits : noms, prix (FCFA), tailles, versets | `src/config/products.ts` |
| Photos produits | dossier `src/assets/products/`, puis imports en haut de `src/config/products.ts` |
| Images lookbook / manifeste | dossier `src/assets/lookbook/`, puis imports en haut de `src/config/lookbook.ts` |
| **Modèle 3D `.glb`** | dépôt dans `src/assets/models/` : il remplace automatiquement le hoodie procédural (voir `src/components/three/Garment.tsx`) |
| Impressions sur le hoodie 3D | `drawFront()` / `drawBack()` dans `src/components/three/garmentTextures.ts` |
| Logo | `src/components/ui/Logo.tsx` (SVG recréé d'après le logo ; remplaçable par une image) |

Tant que le lien WhatsApp n'est pas renseigné, les boutons WhatsApp affichent un message qui rappelle de le faire.

## Architecture

```
index.html
src/
  main.tsx                     point d'entrée
  App.tsx                      assemblage de la page
  index.css                    thème Tailwind (couleurs, polices, utilitaires)
  config/                      ← vos données : marque, produits, lookbook
  lib/                         smooth scroll, WhatsApp, prix, logo, notifications
  store/                       état de la scène 3D, panier, interface
  assets/                      photos produits, lookbook, modèles .glb
  components/
    three/                     scène Three.js / React Three Fiber
      SceneCanvas.tsx          canvas fixe, lumières, caméra
      Garment.tsx              choisit entre votre .glb et le hoodie procédural
      ProceduralHoodie.tsx     hoodie généré en code
      garmentGeometry.ts       géométrie du hoodie
      garmentTextures.ts       trame du tissu et impressions
    layout/                    preloader, header, menu plein écran, panier, footer
    sections/                  hero, scrollytelling, collection, manifeste, galerie, contact
    ui/                        logo, bouton magnétique, curseur, image shader, cartes produit…
```

## Stack

- React + TypeScript + Vite
- Tailwind CSS
- Three.js, React Three Fiber, Drei
- GSAP + ScrollTrigger
- Lenis (smooth scroll)

## À savoir

- Le build produit un seul fichier `dist/index.html` : tout est inclus, aucun fichier externe à héberger à part les polices Google.
- Le site fonctionne sans WebGL (une photo remplace le modèle 3D) et respecte le réglage système « réduire les animations ».
- Site développé par Brou Etien Jacques Ezéchiel — CEO de Lightbrou Creation.
