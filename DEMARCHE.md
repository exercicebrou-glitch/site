# Démarche — conception et réalisation du site Clother Trust

Ce document retrace, étape par étape, comment le site a été pensé et construit, de la consigne initiale jusqu'au fichier final `dist/index.html` prêt à être mis en ligne.

---

## 1. Comprendre le brief

La demande : une landing page immersive, style « Awwwards », pour une marque de streetwear chrétienne fictive, avec :

- un écran de chargement avec compteur 0 → 100 % ;
- un hero avec modèle 3D interactif (parallaxe souris, rotation) et typographie géante en `mix-blend-difference` ;
- un scrollytelling où le modèle pivote, zoome et change de lumière ;
- une collection en carrousel horizontal contrôlé par le scroll, avec survol « distorsion » ;
- header fixe, menu plein écran, panier en tiroir latéral ;
- thème sombre (#0a0a0a / #f5f5f5) avec une accentuation or ;
- stack imposée : React + Tailwind + React Three Fiber/Drei + GSAP/ScrollTrigger + Lenis.

Les précisions métier : la marque s'appelle **Clother Trust** (logo fourni : le « t » de Clother et le « T » de Trust forment une croix), elle est basée à **Abidjan (Côte d'Ivoire)**, sa mission est d'« évangéliser par de belles images », le contact se fait par **WhatsApp**, et le crédit demandé est **Brou Etien Jacques Ezéchiel, CEO de Lightbrou Creation**.

## 2. Choix techniques et d'architecture

| Besoin | Choix | Pourquoi |
| --- | --- | --- |
| Rendu 3D | Three.js + `@react-three/fiber` + `@react-three/drei` | Le modèle doit flotter, réagir à la souris et être piloté au scroll : il faut une boucle de rendu continue. |
| Modèle 3D | Hoodie **généré en code** (procédural) + emplacement prévu pour un `.glb` | Aucun fichier 3D n'était fourni : plutôt qu'un placeholder gris, la géométrie est construite en TypeScript (torse, manches, capuche, poche, cordons) avec des impressions dessinées sur canvas. Un `.glb` déposé dans `src/assets/models/` remplace tout automatiquement. |
| Pilotage au scroll | GSAP + ScrollTrigger, branché sur **Lenis** | Lenis donne le défilement inertiel ; en le branchant sur le ticker de GSAP, ScrollTrigger et Lenis restent synchronisés. La scène 3D est animée en écrivant dans un objet mutable (`src/store/scene.ts`) lu par la boucle de rendu : zéro re-render React, 60 fps. |
| Textes / images | React + Tailwind CSS v4 | Atomicité des composants, thème centralisé dans `index.css`. |
| Panier / commande | React context + `localStorage` + **WhatsApp (`wa.me/…?text=…`)** | Pas de serveur : le panier survit au rechargement, et la « commande » est un message WhatsApp pré-rempli. |
| Images produits | Générées par IA, recadrées en 900×1200, recompressées | 6 produits + 4 images éditoriales, fond noir + lumière dorée pour coller à la DA. Aucune lettre de texte dans les images (évite les caractères déformés). |
| Logo | Recréé en **SVG vectoriel** d'après le logo fourni | Géométrie exacte (la croix = t/T fusionnés), poids nul, animable (montée en rideau, fusion avec la 3D). |
| Curseur, grain, modales | CSS + petits composants React | Ambiance éditoriale (grain pellicule fixe) sans dépendre d'images. |

Architecture retenue (tout est dans `src/`) :

```
config/    → données à personnaliser (marque, WhatsApp, réseaux, produits, lookbook)
lib/       → outils (lenis, whatsapp, prix, logo, toasts, webgl)
store/     → état global (scène 3D, panier, UI) + scène 3D mutable
assets/    → photos produits, lookbook, dossier models/ pour un .glb
components/
  three/   → scène 3D (canvas, hoodie procédural, textures, .glb)
  layout/  → preloader, header, menu plein écran, panier, footer
  sections/→ hero, scrollytelling, collection, manifeste, galerie, contact
  ui/      → logo, bouton magnétique, curseur, image shader, cartes, modale…
```

**Point clé de conception** : un seul fichier de configuration (`src/config/site.ts`) concentre tout ce que le client doit renseigner (lien WhatsApp, réseaux sociaux, crédit…). Tant que le lien WhatsApp est vide, les boutons affichent un message d'aide au lieu d'échouer silencieusement.

## 3. Direction artistique

- Fond **noir profond #0a0a0a**, texte **blanc cassé #f5f5f5**, accent **or #f0c75e** (rappelle la lumière du message évangélique).
- Typographies : **Anton** (titres massifs), **Archivo** (texte), **Instrument Serif** italique (citations de versets), **JetBrains Mono** (étiquettes techniques « fig. 01 », coordonnées GPS d'Abidjan…).
- Grain pellicule fixe en surimpression, curseur personnalisé, ombres douces : l'ensemble vise l'esthétique éditoriale luxueuse.

## 4. Construction, section par section

1. **Socle** : installation des dépendances (`three`, `@react-three/fiber`, `@react-three/drei`, `gsap`, `lenis`, `lucide-react`), thème Tailwind, `index.html` (titre, méta, polices Google, favicon croix).
2. **Assets** : génération des 10 visuels (6 produits 3:4, 4 éditoriaux), vérification sur planche-contact, recadrage/compression (~1,5 Mo total).
3. **Logo vectoriel** : géométrie du lockup recalculée pour que la croix soit un seul élément animé.
4. **Scène 3D** : géométrie procédurale du hoodie (surface paramétrique en abscisse curviligne pour des impressions non déformées), trame du molleton en carte de normales, déplié du torse avec logo poitrine + croix/verset dans le dos, lumières (key/rim/fill), environnement studio généré par `<Lightformer>`, halo doré en shader, caméra pilotée par `sceneState`.
5. **Preloader** : compteur animé, attente des polices, rideau en 6 panneaux, puis révélation synchronisée du hero et du modèle 3D.
6. **Hero** : logo géant en `mix-blend-difference` (une seule couche au-dessus de la scène 3D), parallaxe souris, CTA magnétique.
7. **Scrollytelling** : section de 600vh en `sticky`, timeline GSAP scrub : 4 chapitres (rotation, zoom, lumières) + mots géants en contour + blocs de texte + barre de progression. Versions desktop et mobile (`gsap.matchMedia`).
8. **Collection** : piste horizontale translatée par le scroll (`scrollWidth - viewport`), cartes avec distorsion WebGL au survol (onde + aberration chromatique, créée à la volée et détruite au repos), tailles/prix en rapide, modale d'aperçu.
9. **Manifeste, galerie, contact** : texte qui s'illumine mot à mot, images en volet avec parallaxe, formulaire qui ouvre WhatsApp avec le message pré-rempli.
10. **Navigation** : header fixe, menu plein écran (clip-path + liens en cascade + aperçu image), tiroir panier (slide-over, quantités, total, commande WhatsApp), toast de confirmation.

## 5. Tests et itérations (contrôle qualité réel)

Le site a été ouvert dans un navigateur headless (Playwright + Chromium) à chaque étape, avec captures d'écran du hero, des 4 chapitres, de la collection, du manifeste, de la galerie, du contact, du footer, du menu, du panier, de la modale et du mobile (390×844) :

- **Bug 1** : le preloader restait bloqué à 100 % → `tweenTo` mettait la timeline en pause sans la relancer → remplacé par `addPause` + `tl.play()` quand les polices sont prêtes.
- **Bug 2** : logo géant invisible dans le hero (les deux copies en `mix-blend-difference` s'annulaient) → une seule couche, au-dessus de la 3D.
- **Bug 3** : la trame du tissu utilisait le mauvais jeu d'UV → `texture.channel = 1`.
- **Bug 4** : animation du logo en `translateY(105%)` interprétée en pixels par GSAP → état initial posé par `gsap.set` (`yPercent`), conteneur en `aspect-ratio` pour que les `clip-path` aient une hauteur.
- **Bug 5** : tiroir panier hors écran → classe `translate-x-full` retirée, position initiale posée par GSAP (`xPercent: 100`).
- Vérifications : typage `tsc --noEmit` propre, build Vite OK, rendu desktop + mobile, interactions (menu, survol, ajout panier, modale, toast WhatsApp).

## 6. Livraison

- `npm run build` produit **un seul fichier `dist/index.html`** (images et 3D intégrées) : il suffit de le déposer sur n'importe quel hébergement statique (Netlify, Vercel, hébergeur classique…).
- Personnalisation client centralisée dans `src/config/site.ts` (lien WhatsApp `https://wa.me/2250501423147`, TikTok, Facebook, crédit avec contact `+225 07 77 45 04 09`) et dans `src/config/products.ts` / `src/config/lookbook.ts` pour les contenus.
- Dépôt d'un `.glb` dans `src/assets/models/` → le modèle 3D personnalisé remplace automatiquement le hoodie procédural.

---

*Site développé par Brou Etien Jacques Ezéchiel — CEO de Lightbrou Creation.*
