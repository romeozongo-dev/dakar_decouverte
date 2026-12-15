# Dakar Découverte

Interface statique de « Dakar Découverte », réalisée avec Tailwind CSS.
Thème : le car rapide de Dakar, avec ses couleurs et ses bandes peintes.

## Lancer le projet

    npm install
    npm run build

Puis ouvrir `index.html` dans le navigateur.

## Étapes de réalisation

1. **Configuration** : installation de Tailwind (`npm install tailwindcss @tailwindcss/cli`), création de `input.css`, génération de `output.css`.
2. **Personnalisation** : couleurs `sunuvert`, `sunujaune`, `sunurouge` et `carbleu` avec `@theme`, classe `bande` avec `@utility`, composants `btn`, `lien` et `champ` avec `@layer components` et `@apply`.
3. **Page d’accueil** : en-tête et navigation, présentation de l’application, liens vers la liste et le formulaire, trois lieux mis en avant.
4. **Liste des lieux** : six cartes avec nom, catégorie, adresse, image, description et lien vers la fiche, dans une grille responsive.
5. **À venir** : fiches détaillées et formulaire de proposition.

## Page d’accueil

![Page d’accueil](captures/accueil.png)

## Liste des lieux

![Liste des lieux](captures/liste.png)

## Styles Tailwind utilisés

- Typographie : `font-serif`, `text-4xl`, `font-bold`
- Couleurs et arrière-plans : `bg-carbleu`, `bg-linear-to-b from-sunujaune to-amber-300`
- Dimensions : `w-full`, `max-w-6xl`, `h-44`
- Bordures : `border-4`, `rounded-t-[2rem]`
- Espacements : `p-4`, `mt-8`, `gap-6`
- Alignements : `flex`, `justify-between`, `items-center`, `grid`
- Responsive : `sm:`, `md:`, `lg:`
- États : `hover:-translate-y-1`, `focus-within:border-sunurouge`

## Crédits des images

À compléter : lien, auteur et licence de chaque photo.
