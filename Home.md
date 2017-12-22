# présentation du sujet

L’objectif est d’implémenter deux structures de données pour réaliser un
dictionnaire de mot :
* Le **trie Patricia**. C’est un trie compacte qui fusionne les noeuds n’ayant pas de
* frères avec leur noeud parent.
* Le **trie Hybride**. C’est un arbre ternaire dont chaque noeud pointe vers son
* noeud frère inférieur, supérieur, et vers son noeud fils.
* Chacun permet à sa façon d’éviter de stocker plusieurs fois les mêmes données 


# Le Trie Patricia

![affichage console d'un trie patricia](https://github.com/vincenthavinh/algav_tries_Patricia_Hybrides/blob/master/media-20171222.png)

_NB : Dans cet affichage, les pointeurs vers null de chaque tableau de fils ne sont pas représentés,
les {} indiquent le tableau de fils du noeud.
Le symbole spécial représente le char de Fin de mot_

Structure :  
`Noeud {`  
   `StringBuilder arcParent;`  
`	Noeud [tailleAlphabet] fils;`  
`}`  
`Patricicia {`  
`	Noeud racine;`  
`}`

# Trie Patricia : Implémentation 
Le langage choisi est Java. Cependant, il a été décidé d’ignorer certains paradigmes propres à Java, pour une plus grande clarté du code. Par exemple, les variables de la classes Noeud sont déclarées publiques pour pouvoir se passe de getter/setter.  

Primitives implémentées :  
 
void **ajout** (String mot)  
boolean **recherche** (String mot)  
boolean **suppression** (String mot)  
int **comptageMots** ()  
List<String> **listeMots** ()  

# Utilisation du code fourni

3 classes du package test permettent d’utiliser le code fourni :

* _Brouillon.java_, testant les fonctionnalités sur l’exemple de base.
* _BrouillonShakespeare.java_, testant les fonctionnalités avancée sur hamlet.txt
* _MesureTemps.java_, mesurant le temps moyen pour ajouter, rechercher et supprimer un mot pour tous les textes fournis.
