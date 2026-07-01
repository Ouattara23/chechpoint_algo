Algorithme SommeElementsDistincts

Début

    // Déclaration des tableaux
    Ensemble1 ← [3, 1, 7, 9]
    Ensemble2 ← [2, 4, 1, 9, 3]

    Somme ← 0

    // Parcourir le premier tableau
    Pour i ← 0 à Taille(Ensemble1) - 1 Faire

        Trouve ← Faux

        Pour j ← 0 à Taille(Ensemble2) - 1 Faire
            Si Ensemble1[i] = Ensemble2[j] Alors
                Trouve ← Vrai
            FinSi
        FinPour

        Si Trouve = Faux Alors
            Somme ← Somme + Ensemble1[i]
        FinSi

    FinPour

    // Parcourir le deuxième tableau
    Pour i ← 0 à Taille(Ensemble2) - 1 Faire

        Trouve ← Faux

        Pour j ← 0 à Taille(Ensemble1) - 1 Faire
            Si Ensemble2[i] = Ensemble1[j] Alors
                Trouve ← Vrai
            FinSi
        FinPour

        Si Trouve = Faux Alors
            Somme ← Somme + Ensemble2[i]
        FinSi

    FinPour

    Afficher "La somme des éléments distincts est : ", Somme

Fin