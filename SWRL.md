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