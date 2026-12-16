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
5. **Fiche détaillée d’un lieu** : nom, catégorie, adresse, image, description complète, horaires et bouton de retour, réalisés en commits successifs. Six fiches au total.
6. **À venir** : formulaire de proposition d’un lieu.

## Page d’accueil

![Page d’accueil](captures/accueil.png)

## Liste des lieux

![Liste des lieux](captures/liste.png)

## Fiche détaillée d’un lieu

### Étape 1 : structure de la page
![Étape 1](captures/fiche-1.png)

### Étape 2 : nom, catégorie et adresse
![Étape 2](captures/fiche-2.png)

### Étape 3 : image et description complète
![Étape 3](captures/fiche-3.png)

### Étape 4 : horaires
![Étape 4](captures/fiche-4.png)

### Étape 5 : bouton de retour à la liste
![Étape 5](captures/fiche-5.png)

### Étape 6 : mise en page responsive
Sur écran large, l’image et le texte sont côte à côte (`md:grid-cols-2`).
![Étape 6](captures/fiche-6.png)

### Étape 7 : les cinq autres fiches
![Étape 7](captures/fiche-7.png)

## Styles Tailwind utilisés

- Typographie : `font-serif`, `text-4xl`, `font-bold`
- Couleurs et arrière-plans : `bg-carbleu`, `bg-linear-to-b from-sunujaune to-amber-300`
- Dimensions : `w-full`, `max-w-6xl`, `h-44`, `h-72`
- Bordures : `border-4`, `border-l-8`, `rounded-t-[2rem]`, `rounded-2xl`
- Espacements : `p-4`, `mt-8`, `gap-6`, `gap-8`
- Alignements : `flex`, `justify-between`, `items-center`, `grid`
- Responsive : `sm:`, `md:`, `lg:`
- États : `hover:-translate-y-1`, `focus-within:border-sunurouge`

## Crédits des images

À compléter : lien, auteur et licence de chaque photo.
