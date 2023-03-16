**8/12**

démo modèle sur machines de l'école


à faire : 
- Réussir a installer tensorflow 2.2 pour faire tourner DNN
- Récupérer les données récentes et les modifier pour qu'elles soient de la même forme que celles qu'utilisent les modèles (2014/2015)
- Retrouver les résultats 
- Modèle LEAR : comprendre comment varie la valeur des paramètres au cours de l'apprentissage

**13/12:**

- travailler avec de nouvelles données (plus récentes )

- comparaison entre les forecast des fournisseurs Air Liquide et forecast lear, dnn (mettre en forme pour que ça colle avec calcul de métrique)

- essayer de nouveaux features : prix du gaz (dans le nord, ex=pays bas : marché ttf) -> voir entsog pour les données

- étudier l'impact d'éléments extérieur sur le prix (donnée de maintenance prévue …)

- tester de nouveaux modèles : neural-prophet …

**18/01/2023**
Sokhna, Mohamed et Dorian

output nécessaires : 
- Questions pour Thomas
- Décider comment 

**19/01/23**
Thomas, Robin, Mathieu ,Sokhna, Mohamed, Dorian

Montrer les autres métriques
Faire tourner les modèles sur les données belgique
regarder ecart type en + des moyennes et des métriques 

Ne passer que de l'UTC dans les modèles (mais quand même prendre données depuis timezone local)
tout passer en UTC

Montrer la comparaison entre données papier et données réelles.

**26/01**
à discuter : Objectif du projet, 

-Envoyer email pour demander données manquantes à RTE.
-Ecrire au publieur du github pour demander comment les données ont été générées.
-Faire tourner les modèles sur les données récentes et non récentes non décalées 
-step 4 chercher modèles plus avancées, challenger les forecast qu'il s'achètent
-checker site EDF pour les annonces de maintenances (https://www.edf.fr/en/the-edf-group/who-we-are/activities/optimisation-and-trading/list-of-outages-and-messages/list-of-outages)
-refaire le df pour les données fournisseur

**02/03**
hyp gaussianité faussée quand bcp de bruit, c'est pourquoi from 10-21 on a de moins bons résultats ?
investiguer saut, pk erreur reste mauvaise après le saut alors qu'elle était meilleure avant ?
tracer monotone erreur ==> propriété des erreurs
err publi ancienne données, comparaison ==> fait
mettre les graphs dans le wiki

Pour la prochaine fois : 
- investigation du saut dans les graphes MAE et MAPE;
- Moyenne de la variabilité des modèles ? : classer les erreurs des modèles et tracer les courbes -> pptés des erreurs faites par les modèles
- niveau d’erreurs des modèles par rapport à la publication (au moins sur 2021)\

Après:
- nouveaux modèles
- nouveaux features
