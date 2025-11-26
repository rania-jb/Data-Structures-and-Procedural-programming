# README

## Algorithme 1 : Somme des éléments distincts (`sumDistinct`)

**Description :**  
Calcule la somme de tous les éléments qui sont présents dans **un seul des deux tableaux** (T1 ou T2).

**Fonctionnement :**  
- Parcourt chaque élément de T1 et le compare à tous les éléments de T2.  
- Si l’élément n’est pas présent dans T2, il est ajouté à la somme.  
- Répète le même processus pour chaque élément de T2.  
- Affiche la somme finale.

---

## Algorithme 2 : Produit scalaire et orthogonalité (`dot_product` / `CheckOrthogonality`)

**Description :**  
- Calcule le produit scalaire de deux vecteurs.  
- Vérifie si deux vecteurs sont orthogonaux (produit scalaire = 0).  
- Peut traiter n couples de vecteurs.

**Fonctionnement :**  
1. **Procédure `dot_product`** : calcule le produit scalaire et le stocke dans une variable `ps`.  
2. **Algorithme `CheckOrthogonality`** : lit les vecteurs, appelle `dot_product`, puis teste si `ps = 0`.  
3. **Version fonction** : `dot_product` retourne directement le produit scalaire.

