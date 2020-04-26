```
  _____                     __       _                     
 |  __ \                   / _|     | |                    
 | |__) |__  __ _  ___ ___| |_ _   _| |_ __   ___  ___ ___ 
 |  ___/ _ \/ _` |/ __/ _ \  _| | | | | '_ \ / _ \/ __/ __|
 | |  |  __/ (_| | (_|  __/ | | |_| | | | | |  __/\__ \__ \
 |_|   \___|\__,_|\___\___|_|  \__,_|_|_| |_|\___||___/___/
                                                           
```                                                        


# Objectif

Disposer d'un outil de simulation du comportement et de la supervision d'un réseau intelligent multiénergie.

Dans un premier temps, les équipements physiques sont simulés. Dans la phase de déploiement, ces équipements deviendront "réels", auront leurs comportements propres et ne seront plus simulés.

# Principes généraux


Le réseau est modélisé comme un ensemble d'entités (détaillés ci-après) structurées sous forme d'arbres interconnectés.

Les entités échangent des messages contenant les informations nécessaires à la prise de décisions et à construction d'indicateurs clés (énergétiques, économiques, environnementaux ou tout autres).  

> L'information transportée par les messages n'est pas figée et peut être étendue en fonction des besoins.

La prise de décision (ie supervision du réseau) nécessite l'enchaînement de deux phases dites ascendante et descendante:

* la phase **ascendante** correspond au recueil des besoins (ie consommation ou production). Il s'agit d'une phase de *bilan*.
* la phase **descendante** correspond à la distribution de l'énergie. Il s'agit d'une gestion des *flux*.

Entre les deux phases interviennent les décisions.

Les messages sont transmis au travers de *ports* qualifiés "d'entrée" ou "de sortie". A chaque phase correspond un sens de transmission des messages

* pendant la phase ascendante, les messages transitent d'un port de sortie vers un port d'entrée
* pendant la phase descendante, les messages transitent d'un port d'entrée vers un port de sortie

> Un port d'entrée ne peut être connecté qu'à un seul port de sortie. Un port de sortie peut être connecté à plusieurs ports d'entrée.

![global](https://user-images.githubusercontent.com/7439775/80304827-e392c380-87b8-11ea-91cc-5db9d864ded0.png)

## Contenu des messages

-- A rédiger --


# Description des entités

## L'Agent

Un agent représente l'entité légale responsable de équipements et des contrats qui leur sont associées. 

L'agent réalise également la synthèse de tous les flux (internes et externes) d'information (argent, énergie, CO2, etc.) qui interviennent dans son périmètre.

Les agents peuvent présenter une structure hiérarchique.

Par défaut, tout équipement se comporte comme un agent.


## La Nature

Il s'agit de la nature physique d'un vecteur énergétique manipulé par l'application : Electricté, chaleur, etc. 

La nature permet d'assurer la cohérence du modèle et en particulier de tenir compte des efficacités des opérations de conversions.

Les natures sont définies librement. 

> Sur le schéma, deux natures sont utilisées : Electricité (en bleu) et Chaleur (en rouge).


## Le device

Il s'agit d'un équipement producteur et/ou consommateur d'énergie. Il est associé à une seule nature.


Un device possède un état interne dynamique dont il assure l'évolution en fonction des paramètres de son environnement.

> Dans la version actuelle, les devices sont simulés à l'aide de modèles physiques spécifiques à leur fonction (chauffage, production d'ECS, production d'un champ PV, etc.) Lorsque la phase d'expérimentation, ces équipements seront des dispositifs réels et l'état ne sera plus sous la responsabilité d'un modèle.

Un device doit être capable de fournir, à un instant donné, différentes informations concernant sa consommation ou sa production (cf. plus bas.)

> Graphiquement, un device possède un connecteur unique ("port") prenant la forme d'un triangle sortant indiquant le sens de communication de l'information sur son état interne. Sa couleur est associée à la nature correspondante.

Sur un intervalle de temps donné, un device peut être soit consommateur, soit producteur, mais ne peut pas simultanément se positionner en tant que consommateur et producteur.


## Le Convertisseur/Stockeur


Le convertisseur/stockeur est un dispositif capable de :

* convertir l'énergie d'une nature à une autre
* de stocker de l'énergie

Il se présente sous la forme d'un équipement présentant deux ports qui peuvent avoir des natures différentes (cas d'un convertisseur).

Sur un intervalle donné, chaque port ne peut s'afficher qu'en consommateur ou producteur. Cependant, rien n'empèche d'avoir simultanément un port en "producteur" et l'autre en "consommateur"


# L'agrégateur

L'agrégateur est l'élément responsable de la prise de décision dans la gestion de l'énergie.

Il communique via deux ports:

* le port de sortie est similaire à celui des devices ou des convertisseurs/stockeurs (même symbole). C'est par son intermédiaire qu'il fait remonter les informations nécessaires agrégées venant des équipements sous sa responsabilité.
* le port d'entrée permet de recevoir les informations en provenance des équipements dont il est responsable. Ce port est symbolisé par un triangle entrant.

> La "connexion" entre deux équipements quelconques se fait donc toujours d'un port "sortant" vers un port "entrant". Ceci est très important dans la mesure où la structure du réseau -- équipements et leurs connexions -- est susceptible de changer. Il est en particulier nécessaire de pouvoir:

> * ajouter un agrégateur entre deux équipements déjà connectés
> * ajouter un nouvel équipement (device ou convertisseur/stockeur) à un agrégateur existant.

A chaque itération de supervision, le fonctionnement de l'agrégateur se décompose en plusieurs phases symbolisées sur le diagramme de séquence ci dessous.

![SequenceAgrégateur](https://user-images.githubusercontent.com/7439775/80304845-0ae99080-87b9-11ea-8bb5-b1102d1b3e6c.png)


> Le terme de "besoin" est utiliser indifféremment pour représenter une consommation à appeler ou une production à fournir.

On retrouve quatre phases principales:

1. La phase de recueil des **besoins estimés** des équipements de niveau inférieur et la définition du besoin aggrégé à faire remonter à l'aggrégateur de niveau supérieur. Cette étape fait intervenir la Stratégie retenue, ainsi que le Contrat qui lie chaque équipement à l'agrégateur. Cette phase se termine par la transmission du besoin vers l'agrégateur de niveau supérieur.

2. La phase de répartition des flux alloués vers les équipements connectés. Les arbitrages nécessaires se font en considérant la Stratégie (globale à l'aggrégateur) et les Contrats (propres à chaque équipement connecté). Cette phase se termine par la notification des flux allouées aux différents équipements.

> Etapes 1 et 2 correspondent à une phase prévisionnelle.

3. Cette phase est similaire à la  phase 1 précédente mais sur les es **besoins réels** 
4. La dernière phase est similaire à la phase 2.

> Etapes 2 et 3 correspondent à une phase de réalisation. Elles permettent de corriger les estimations, de maintenir les bilans à jour et d'appliquer les pénalités éventuelles pénalités prévues dans les contrats.


## La Stratégie

La stratégie permet d'indiquer à l'agrégateur la façon dont il doit effectuer les choix, notamment lorsque la quantité d'énergie dont il a besoin est supérieure à l'énergie dont il peut disposer. 

## Le contrat

Un contrat lie un équipement (y compris agrégateur) à l'agrégateur de niveau immédiatement supérieur.

Le contrat permet de modifier le contenu des messages échangés pendant les deux phases.

> Cela permet par exemple de limiter la puissance appelée ou de diminuer la priorité associée à l'équipement.

Les contrats qui sont "portés" par les ports de sortie (triangle sortant).


## Le broker

Les traitements de l'information nécessitent que la structure arborescente soit toujours respectée (le port "sortie" d'un équipement est toujours connecté à un agrégateur unique de niveau supérieur). Cette contrainte interdit le choix, pour un équipement donné, du "fournisseur" (ie agrégateur) lui proposant de meilleures conditions.

Cette contrainte peut être levée par l'utilisation d'un Broker dont le rôle est de mettre régulièrement en concurrence plusieurs fournisseurs et de modifier la structure locale du réseau en conséquence.

La modification structurelle qui découle de la mise en concurrence de fournisseurs par le Broker ne peut intervenir qu'en dehors des phases de propagation de l'information (phases ascendante et descendante).

> La périodicité de mise en concurrence est librement paramétrable. Elle peut être automatique à chaque cycle, périodiquement ou même lancée manuellement.







