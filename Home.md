# présentation du sujet

L’objectif est d’implémenter deux structures de données pour réaliser un
dictionnaire de mot :
- Le trie Patricia. C’est un trie compacte qui fusionne les noeuds n’ayant pas de
frères avec leur noeud parent.
- Le trie Hybride. C’est un arbre ternaire dont chaque noeud pointe vers son
noeud frère inférieur, supérieur, et vers son noeud fils.
Chacun permet à sa façon d’éviter de stocker plusieurs fois les mêmes données 


# Le Trie Patricia

Structure : 
> Noeud {<br />
>     StringBuilder arcParent;<br />
>     Noeud [tailleAlphabet] fils;<br />
> }<br />
> Patricicia {<br />
>     Noeud racine;<br />
> }<br />
NB : Le symbole représente le char de Fin de mot