SWRL

Premieres constatations : 
- arbre de classification à envisager grace aux descriptifs OWL
- regles "fines" via les rules
  - la négation semble impossible
  - pas parvenu à une regle du type : "All thing => Truc"
    - workaround = faire une rule inversée qui fait "un seul thing => NoTruc"
    - => c'est problèmatique
    - dans le cas des notes des exercices il faudra donc envoyer au résonneur la meilleure note de l'exo ; celui-ci déduira si il n'a  pas fini l'exercice (si mauvaise note). Et si il n'a pas fini l'exercice, alors tous les exercices qui en dépendent ne seront pas faisables (grisés)

# Prochaine étape : 

- exporter l'ontogie, et instancier des cas de tests pour voir les conclusions
- exemple: création de 3 exos, et indiquer la dépendence
- exemple: avoir des notes pour chacun de ces exos, et voir ceux qui sont proposés
- exemple: avoir des notes, calculer la moyenne, et en déduire la classification de l'étudiant

# Dates

- peux de builtins basés sur les dates sont implémentées dans pellet.
  - une solution est de pousser dans la base de fait, des délais précalculés par java
  - une autre solution est d'étendre les builtin (méthodes décrites ici https://semwebguy.wordpress.com/2011/01/04/how-to-extend-pellet2-2-2s-swrl-built-in-support-with-your-custom-built-in/ et là http://dior.ics.muni.cz/~makub/owl/#java)

# Jena VS Pellet

- l'exemple https://github.com/Complexible/pellet/blob/master/examples/src/main/java/org/mindswap/pellet/examples/IncrementalConsistencyExample.java montre qu'il est plus efficace d'utiliser Pellet directement et non Jena interfacé (plus performant)
- l'exemple https://github.com/Complexible/pellet/blob/master/examples/src/main/java/org/mindswap/pellet/examples/BnodeQueryExample.java montre que Pellet et ses DLquerys sont bien plus adaptées pour requéter le OWL que Jena arq. Ici on voit clairement le probleme des Bnodes qui est résolut par pellet
- For best Pellet performance minimize class atoms and maximize property atoms in rules

# Tips Pellet 

- pour automatiquement déduire que des instances sont uniques (dans protégé il faut faire edit>make all individuals distinct) ce qui rajoute l'information dans l'ontologie, via pellet il suffit d'ajouter l'option : 
  - PelletOptions.USE_UNIQUE_NAME_ASSUMPTION = true;


# Constat 

- il semble que les prédicats RDF, ne soient pas compris en tant qu'objectProperties Owl et donc : 
  - je peux pas raisonner directement en transférant le model jena vers celui de pellet
  - En fait non, ils sont compris en tant que data property CF https://groups.google.com/forum/#!topic/pellet-users/s2Uxp2kB2hI

# Exemple de règles

- Rule:  DifferentFrom (?exo1, ?exo2), hasNotFinished(?p, ?exo1), Student(?p), Exercice(?exo1), Exercice(?exo2), dependsOn(?exo2, ?exo1) -> nePasProposerExercise(?p, ?exo2)
  - permet d'introduire une dépendance d'exercice (non retenu, préféré la dépendance de notions)
- Rule: Student(?p), QcmTry(?qcmt), Qcm(?qcm), refersQcm(?qcmt, ?qcm), hasQcmTry(?p, ?qcmt), mark(?qcmt, ?m), lessThan(?m, 10) -> hasNotFinished(?p, ?qcm)
  - en relation avec la dépendance d'exo