# Lab 4 : Questions et Réponses

## 1. Pourquoi devons-nous nous assurer d'être sur la branche « develop » avant de valider notre flux de travail ?
La raison pour laquelle nous devons être sur la branche « develop » est que cette branche sert à 
intégrer et tester de nouvelles fonctionnalités avant d'être poussées vers la branche « main ». 
Le flux de travail doit être testé sur la branche « develop » avant d'être intégré à la version stable du projet.

## 2. Pourquoi le travail de déploiement (CD) ne se fait-il pas sur une branche « feature/* » ?
La raison pour laquelle le travail de déploiement (CD) n'est pas exécuté sur une branche « feature/* » 
est que ces branches sont créées pour le développement et le test de nouvelles fonctionnalités. 
Le déploiement a lieu uniquement sur la branche « main » après la validation du code et du modèle.

## 3. Quel est le but de « needs: ci » ?
« needs: ci » permet de créer une dépendance entre deux tâches. Cela signifie que la tâche avec 
cette instruction attendra la réussite de la tâche CI avant d'exécuter. Si la tâche CI échoue alors 
la tâche dépendante ne se lancera pas.  
## 4. Quelle est la différence entre le cache pip et les artefacts ML ?

Le cache pip est un espace de stockage pour les packages Python pré-téléchargés afin 
d'accélérer les exécutions ultérieures de flux de travail. Les artefacts ML sont les 
résultats générés pendant l'exécution du pipeline, comme un modèle entraîné,un fichier 
de registre et un rapport d'évaluation. Ils peuvent ensuite être téléchargés et utilisés 
plus loin dans d'autres tâches.

## 5. Que se passe-t-il si le score F1 est inférieur au seuil de validation ?
Si le score F1 est inférieur au seuil spécifié, le Quality Gate échoue. Le script renverra 
une erreur et la tâche de validation ML sera marquée comme échouée. Le job CD ne pourra pas 
s'exécuter, car il dépend de la réussite de la validation ML.
## 6. Pourquoi le workflow a-t-il plus de contrôles sur la branche release/* que sur la branche feature/* ?

La branche feature est destinée au développement d'une certaine fonctionnalité et n'a besoin que 
d'un examen de code rapide. La branche release crée une version qui va bientôt être publiée. 
Il est donc nécessaire d'exécuter le pipeline ML avec le contrôle de qualité avant de la fusionner dans la branche principale. 

##7. Pourquoi est-il nécessaire de fusionner les corrections de version dans la branche develop ?
La fusion de ces corrections dans la branche develop est nécessaire afin de s'assurer que les 
futures versions contiennent toutes les modifications effectuées lors de la préparation de la version. Ainsi il n'y aura aucune perte de modifications et il n'y aura pas de différences entre les branches.

##8. Comment est-il possible d'ajouter une étape d'approbation manuelle avant le déploiement en production ?

Il est possible de créer un environnement GitHub nommé « production » dans les paramètres du dépôt 
avec des réviseurs obligatoires et de le spécifier dans la tâche de déploiement continu avec la valeur 
« production ». Ainsi le workflow attendra l'approbation du réviseur pour poursuivre le processus de déploiement.