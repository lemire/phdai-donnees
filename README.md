# Données : l'IA générative dans les mémoires et les thèses au Québec

Ce dépôt contient les classeurs de données de l'article :

> Lemire, D., Longpré, T. et Jauvin, C. *L'empreinte de l'IA générative dans les mémoires et les thèses au Québec : quels enjeux pour la formation aux cycles supérieurs?* Article en préparation

L'étude mesure le vocabulaire devenu plus fréquent depuis la diffusion des grands modèles de langue et en tire une borne inférieure de la part des documents touchés.

## Les deux classeurs

- [`donnees_phdai_soumission.xlsx`](donnees_phdai_soumission.xlsx) (environ 6 Mo). Classeur déposé avec l'article : 39 632 mémoires et thèses analysés, déposés de 2015 à 2026 dans cinq universités (UQAM, Université de Montréal, Université de Sherbrooke, HEC Montréal et Université McGill), dont 19 845 rédigés principalement en français. Le catalogue compte 43 001 documents.
- [`donnees_phdai.xlsx`](donnees_phdai.xlsx) (environ 8 Mo). Même classeur, mis à jour après l'ajout de l'Université Laval : 50 122 mémoires et thèses analysés, six universités, dont 27 418 rédigés principalement en français. Le catalogue compte 53 709 documents. Cette version ajoute les feuilles `Partages`, `Partages_marqueurs`, `Partages_bornes` et `Courbes_mots`.

## Contenu

La feuille `LISEZMOI_README` décrit chaque feuille, et la feuille `Dictionnaire` définit chaque colonne. Les principales feuilles, dans les deux classeurs :

| Feuille | Contenu |
|---|---|
| `Documents` | Les mémoires et thèses du catalogue, un par ligne : université, lien vers la notice publique, année, mois, grade, programme, groupe disciplinaire, langue principale, inclusion et motif d'exclusion. |
| `Disciplines` | Table de correspondance entre les programmes ou départements et les douze groupes disciplinaires (grands domaines de l'OCDE). |
| `Corpus`, `Corpus_flux`, `Exclusions` | Composition du corpus et étapes de sélection. |
| `Lemmes_excedentaires`, `Trajectoires` | Lemmes dont la fréquence dépasse la tendance 2015–2022, avec leurs statistiques. |
| `Courbes_mots` | Pour chaque lemme, la part annuelle des documents qui l'emploient et la tendance d'avant 2023. |
| `Prevalence`, `Prevalence_locale` | Bornes inférieures de la part des textes touchés, par type de texte, année, saison, diplôme, discipline et université. |
| `Placebo` | Tests de falsification. |
| `Partages`, `Partages_marqueurs`, `Partages_bornes` | La procédure refaite sur 50 partages des documents tirés au hasard : bornes de chaque partage et stabilité des marqueurs. |
| `Etalonnage` | Étalonnage de la borne avec des passages révisés par sept modèles de langue. |
| `Genre_prevalence`, `Genre_couverture` | Résultats selon le genre estimé d'après le prénom (agrégats seulement). |

Ces feuilles contiennent tous les résultats agrégés à l'origine des figures, des tableaux et des nombres de l'article. Les cellules sur fond bleu pâle sont des formules qui recalculent les grandeurs principales.

## Reproductibilité

La feuille `Documents` donne, pour chaque mémoire ou thèse, le lien vers sa notice dans le dépôt de son université. Avec la méthode décrite dans l'article, on peut retélécharger le corpus et refaire les calculs. Les textes des mémoires et des thèses restent accessibles dans les dépôts des universités; nous ne les redistribuons pas.

## Éthique

Nous ne publions aucun score pour un document individuel : la méthode mesure un changement d'ensemble et ne permet pas de juger un document. Le classeur ne contient ni le nom des auteurs et des autrices des mémoires et des thèses ni leur genre estimé.

## Licence

Les données sont diffusées sous la licence [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Pour les réutiliser, veuillez citer l'article ci-dessus.

## Contact

Daniel Lemire, Université TÉLUQ — daniel.lemire@teluq.ca
