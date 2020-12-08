This wiki is not up-to-date and is about the old version using nodejs and instagram scraping. We keep it here as a backup... just in case.



Bienvenue sur le wiki de recto verso ! 

En utilisant les photos d'Instagram publiées avec le mot-clé d'une localité (exemple #JeanMacé), Recto Verso mets en lien différentes prises de vue du quartier par entrées thématiques (marché, transport, végétation, etc).
Sur le principe du mémory les joueurs doivent associer via une borne tactile deux images liées à la même thématique, plus rapidement qu'un autre joueur dans le même lieu.
Par cette pratique ludique, chaque utilisateur découvre des points de vue variés, de ce lieu de vie qu'ils partagent avec d'autres habitants, ou des usagers de passage.
Plus d'informations [ici](https://www.erasme.org/RectoVerso) ou sur cette [vidéo](https://vimeo.com/167292622)

# Matériel 

* 2 PC sous Ubuntu 16.04 
* 2 écrans tactile Acer 21.5'
* 1 switch D
* les cables nécessaires (ethernet, alimentation, USB...) 

# Mise en place 
Les modules sont divisés en deux parties : une supérieure avec l'écran et une inférieure avec le PC. De manière à bien emboiter les parties, celles-ci ont été numérotées. Ainsi la partie haute numérotée "1" s'emboite avec la partie basse numérotée "1". Le PC appelé "serveur" peut aller indépendamment dans dans le module 1 ou le module 2.

Pour chacun des deux modules : 
* brancher l'alimentation du PC et de l'écran 
* relier le PC à l'écran en HDMI et USB 
* relier en ethernet le PC au switch 

Brancher l'alimentation du switch. 
Alimenter le tout. 

Pour une belle scénographie regarder le document [fiche d'installation](https://github.com/urbanlab/rectoverso/blob/master/Fiche%20installation%20-%20RectoVerso.pdf) de ce dépot. 

# Installation 
[à faire] 

## Paramétrage IPv4

De manière à ce que les deux PC puissent communiquer en ethernet un réseau IPv4 est construit manuellement. Pour ce faire, sur chaque PC aller dans les paramètres réseau, choisir "filaire" et cliquer sur "options". Dans la tab "Paramétrage IPv4" choisir "Manuel" et cliquer sur "ajouter" pour ajouter la ligne suivante : 
* sur le PC serveur : adresse : 10.0.0.1, masque réseau : 255.255.255.0, passerelle : 10.0.0.128
* sur le PC client : adresse : 10.0.0.2, masque réseau : 255.255.255.0, passerelle : 10.0.0.128. 

![Paramétrage IPv4](https://photos.erasme.org/images/2019/10/03/1.md.png)

En réalité, il est possible de choisir n'importe quelles adresses, masque réseau et passerelle tant que cela est cohérent pour assurer la communication entre les deux PC. 


# Utilisation 
Il est nécessaire d'allumer en premier le PC appelé "serveur" [à vérifier si toujours vrai]. 
Attendre que ce dernier s'allume avant d'allumer le PC "client". 

Logiquement le script doit se lancer tout seul. Sinon il suffit de lancer "go_rectoverso.sh" qui se situe sur le bureau. 

Suivre les consignes d'utilisation et bon jeu !
![Jeu](https://photos.erasme.org/images/2019/10/03/2.md.png) 

Pour créer de nouvelles chambres (nouveaux environnements avec autres photos issues d'instagram), suivre le READ.ME