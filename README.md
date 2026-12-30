# Détection de messages de santé frauduleux

Projet de métaheuristiques, Master IA, Béjaïa.

## Le problème

Le but est de reconnaître si un message sur la santé (ici sur la COVID-19, en anglais) est fiable (`real`) ou frauduleux (`fake`).

Le projet a deux objectifs :

1. maximiser la qualité de la détection ;
2. minimiser le nombre de mots utilisés.

## La modélisation

Chaque solution est un vecteur binaire de 2000 cases, une par terme : 1 si le terme est gardé, 0 sinon.

La fonction à maximiser combine les deux objectifs :

    fitness = 0,7 × F1 + 0,3 × (1 − nombre de mots gardés / 2000)

Le F1 mesure la qualité de la détection sur les données de validation. Au moins un mot doit être gardé.

## Les données

Les données contiennent 10 700 messages : 6420 pour l'entraînement, 2140 pour la validation et 2140 pour le test. Les textes sont nettoyés, puis transformés en nombres avec la méthode TF-IDF.

## Les méthodes

Une régression logistique classe les messages. Quatre méthodes cherchent les meilleurs mots :

- **AG (algorithme génétique)** : fait évoluer les solutions par sélection, croisement et mutation.
- **BGWO (loups gris binaire)** : les solutions se déplacent en suivant les trois meilleures.
- **BGWO + IA** : la régression logistique indique les mots importants pour guider les loups.
- **BGWO + AG + IA** : ajoute à la précédente le croisement et une mutation guidée.

## Les résultats sur le test

| Méthode | Mots gardés | F1 |
|---|---|---|
| Tous les mots | 2000 | 0,907 |
| AG | 489 | 0,851 |
| BGWO | 370 | 0,851 |
| BGWO + IA | 160 | 0,864 |
| BGWO + AG + IA | 159 | 0,865 |

## Conclusion

L'aide de l'IA améliore nettement la recherche : on garde seulement 160 mots, soit 92 % de moins. La qualité baisse d'environ 4 points par rapport à l'utilisation de tous les mots.

La méthode retenue est BGWO + IA, car elle obtient la meilleure fitness en validation (0,897). L'écart avec l'hybride complet sur le test est trop faible pour conclure.

## Limites

Chaque méthode a été exécutée une seule fois. Les données concernent uniquement la COVID-19 en anglais.
