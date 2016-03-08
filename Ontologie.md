# Protégé

* Version 5.0.0 beta 23 (windows, mac ou linux)

## Installer des plugins

### Reasonner Pellet

* > File > Check for plugins > Onglet Download > Check Pellet Reasonner Plugin > Click Install > Wait & Restart Protégé
* > Windows > Views > Ontologie Views > Rule > Drag on the view to add the Rule Panel (cf img rules)
![img rules](https://github.com/Methodo-Stats-Tutor/documentation/blob/master/protege_rules.png)

## Ouvrir l'ontologie

* > File > Open... > `<choisir le fichier /app/mstr/ontologies/int/mstr.owl>`

## Édition de l'arbre des connaissances MSTR

* Les Classes sont éditable dans l'onglet "Classes"
* La racine de l'arbre a pour label : "Concepts MSTR". Son URI est : http://methodo-stat-tutor#ExternalConcept
* Vous pouvez ajouter des nouveaux concepts ; veillez à ajouter un label (rdfs:label) et un commentaire (rdfs:comment) en français (Fr) (voir img commentaire)
![img rules](https://github.com/Methodo-Stats-Tutor/documentation/blob/master/protege_concept_mstr_comment.png)
* Il est possible d'ajouter des label et des commentaires dans d'autres langues
* Il est possible de constituer une hierarchie de concepts avec multi-héritage (graph), si besoin.

## Sauvegarder l'ontologie

* penser à sauvegarder un backup de l'ontologie
* sauvegarder au format rdf.xml, avec pour nom mstr.owl

