Welcome to the documentation wiki!

#SWRL

#Publications

# Ontologies

Elles sont à déposer dans /app/mst/ontologies

## Ontologie Interne

A mettre dans le dossier int/
Il existe une seule ontologie "interne" dans MST. Celle ci est à éditer avec "Protégé 5.x" et à sauvegarder au format rdf.xml, avec pour nom mst.owl
Elle peut référencer les ontologies externes, notamment dans les cas suivants : 
* ajout d'une difficulté à un concept provenant d'une ontologie externe
* ???

## Ontologies Externes

Protocole : 
* Déposer l'ontolgie au format xml/Rdf dans le dossier /app/mst/ontologies/ext/
* Éditer le fichier de configuration /app/mst/config/mst.properties
  * ajouter la nouvelle ontologie, à l'entrée onto.ext, en séparant par un ";"
  * Éditer le fichier json <Nome du fichier ?? >, pour que la nouvelle ontologie soit explorable