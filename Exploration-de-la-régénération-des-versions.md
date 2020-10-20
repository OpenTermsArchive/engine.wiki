# Exploration autour des performances de la régénération des `versions` depuis les `snapshots`

## Problème

Le dépot Versions a plusieurs finalités :
- permettre d'afficher un diff entre deux versions, notamment lorsque l'utilisateur reçoit une notification de changement, qu'il puisse visualiser simplement les modifications qui ont eu lieu.
- permettre d'explorer les changements signifiants dans les documents suivis.
- proposer un corpus documentaire des dernières versions de l'ensemble des documents des services suivis.
- servir de dataset pour la recherche.

Il est donc important que le dépôt des `versions` constitue un dataset de qualité, pour fournir des informations pertinentes aux utilisateurs.

Dans cet objectif, on considère les contraintes suivantes comme étant nécessaires :
- Les versions doivent être ordonnées chronologiquement, pour que la navigation dans l'historique d'un document soit intuitive.
- Les versions ne doivent pas correspondre à du bruit, elles ne doivent correspondre qu'a des changemens signifiant.
- Chaque version doit contenir un lien vers le snapshot qui à été utlisé pour la générer.

Or actuellement, on constate les problématiques suivantes dans le dépôts des `versions` :
- Présence de bruits dans les versions : changements d'url ou de structure dans les documents suivis.
- Présence de commits de refilter : liés au mise à jour des urls et des selecteurs dans les déclarations de services ou encore à l'évolution du code de CGUs.
- Présence de commits dus aux évolutions du code : renomages des types, renomages des services, modifications de la documentation dans le depôt.
- Présence de commits non ordonnés : liés à l'import de l'historique de ToSBack dans snapshots ou encore à l'import de snapshots correspondant à des documents archivés fournis par les services eux-mêmes.

La solution envisagée afin de fournir un dataset de qualité consiste donc à pouvoir regénérer les `versions` à partir des `snapshots`.

## Solutions

On parcourt les commits de snapshots un à un après les avoirs réordonnés (en mémoire) et on crée un commit de version à chaque fois, en évitant les commits correspondant à du bruit et en effectuant les éventuels renommages.

Cela implique de pouvoir versionner les filtres des services (utilisés pour générer la version à partir du snapshot).
Voir https://github.com/ambanum/CGUs/issues/156.

## Performance

Actuellement on estime la durée du processus à environ 16 heures pour 100 000 commits. On a également noté que l'évolution de la durée n'est pas linéaire, plus il y a de commits dans `snapshots` plus le temps moyen par commit augmente.

### Analyse

Il apparait que l'opération la plus coûteuse soit le fait d'accéder au contenu d'un commit (checkout). Également, plus le commit est ancien dans l'historique git considéré, plus cette opération prend du temps.
Par exemple, sur un historique contenant environ 100 000 commits, l'accès au contenu du commit le plus ancien prend environ 1000ms alors que l'accès au commit le plus récent ne prend que 100ms.

### Solutions envisagées

#### 1. En conservant le système sous git

##### Découpage en sous répos

L'accès au contenu d'un commit étant d'autant plus long qu'il est ancien dans l'historique considéré, l'idée est de travailler successivement sur des sous-ensembles ordonés de cet historique.
Cela revient à tronquer l'historique, effectuer la navigation sur le commits restants et regénerer les versions correspondantes. Puis créer un autre sous ensemble de l'historique qui contient un nombre arbitraire de commits suivants les commits sur lesquels on est déjà passer et effectuer le traitement.

Pour créer un sous ensemble de l'historique avec git :
- Créer un clone d'un sous ensemble de N commit à partir du snapshot local : `git clone --depth <N> "file://local/path/snapshots" snapshots-tmp` avec `N` correspondant à la position du premier commit que l'on souhaite avoir dans le bloc par rapport au dernier commit de l'historique
- Supprimer tous les commits plus anciens que le commit que le dernier commit que l'on souhaite conserver dans le bloc : `git reset --hard <sha>` avec `sha` correspondant à l'identifiant du dernier commit que l'on souhaite avoir dans le bloc.
- Nettoyer git pour s'assurer que la navigation dans l'historique soit performante : `git gc`

Il faut donc découper l'historique en bloc chronologiquement ordonés, ce qui nous mène à la problématique qui suit.

##### Découpage et réordonnencement de blocks de snapshots

Parce que les commits de snapshots ne sont pas ordonnés, on ne peut pas simplement créer des blocs de taille fixe à partir de l'historique git (sinon, on traiterait les commit dans le désordre).
Il est nécessaire de créer des blocs dont les commits sont ordonnées au sein du bloc mais aussi par rapport aux autres blocs : par exemple tous les commits du premier bloc traités doivent être plus anciens que les commits de tous les autres blocs.

L'idée est donc de créer des blocs ordonnées les uns par rapport aux autres : à partir de l'historique git, on cherche les commits qui ne sont pas à leur place (dont la date est antérieure à celle de son prédécesseur).

Chacun des ces commits représente le premier commit d'un bloc. Ce bloc s'étend jusqu'au précedent le point de départ du bloc suivant.
On obtient ainsi des blocs dont les commits sont ordonnées.

Il reste à ordonner les blocs entres eux (note, il est possible d'avoir à découper un bloc pour pouvoir y placer un autre).

Ces blocs de commit ordonnées chronologiquement, sans recoupement peuvent alors être utilisé avec l'approche précédente (il peut être nécessaire de redécouper ces blocs pour qu'ils aient une taille raisonnable).



#### 2. En passant snapshot dans une DB

L'idée de cette solution est de conserver les `versions` sous git afin de continuer à profiter des avantages que l'outil Github nous procure en terme de navigation et d'affichage des diffs, mais d'enregistrer les snapshosts dans une DB, puisqu'à priori on n'a pas vraiment besoin de naviguer dans les snapshots via une interface ni de voir le diff entre deux snapshots, ce qui permettrait de pouvoir accéder au contenu de manière plus performante.

Cette solution n'a pas encore été explorée techniquement.
