# Ontologie E-commerce (Marketplace multi-vendeurs)

Projet Ontologies et Web Sémantique, Master 2 SII, Université Mouloud Mammeri de Tizi-Ouzou.
Auteures :KHELFANE Amira Sarah , AKRED Meriem.

Ontologie OWL du commerce électronique : clients, vendeurs, produits, commandes, paiements, livraisons, avis et promotions. Elle est construite avec la méthodologie METHONTOLOGY dans Protégé.

## Fichiers
- `ecommerce.owl` : ontologie en RDF/XML
  https://raw.githubusercontent.com/Mi-ra29/ecommerce-ontology/refs/heads/main/ecommerce.owl
- `ecommerce.ttl` : ontologie en Turtle
  https://raw.githubusercontent.com/Mi-ra29/ecommerce-ontology/refs/heads/main/ecommerce.ttl

IRI de l'ontologie : http://www.exemple.org/ontologies/ecommerce
Préfixe : `ecom: <http://www.exemple.org/ontologies/ecommerce#>`

## Contenu
- 23 classes (Personne, Client, Vendeur, Produit, Commande, Paiement, etc.)
- 34 propriétés d'objet (17 relations avec leurs inverses)
- 10 propriétés de données
- Classes définies : ClientFidele, ProduitEnPromotion
- Règle SWRL R1_ClientActif
- Liens externes `owl:sameAs` vers DBpedia (HP, Tizi Ouzou)

## Interroger l'ontologie en SPARQL
1. Télécharger et lancer Apache Jena Fuseki (nécessite Java 17).
2. Ouvrir http://localhost:3030, puis Manage datasets > New dataset (nom : `ecommerce`, type Persistent TDB2).
3. Onglet add data : charger `ecommerce.ttl`, puis upload all.
4. Onglet query : exécuter une requête.

Endpoint local : http://localhost:3030/ecommerce/query

### Exemples de requêtes
Produits de la marque HP :
```
    PREFIX ecom: <http://www.exemple.org/ontologies/ecommerce#>
    SELECT ?p WHERE { ?p ecom:aMarque ecom:HP }
```
Commandes par client :
```
    PREFIX ecom: <http://www.exemple.org/ontologies/ecommerce#>
    SELECT ?client ?cmd WHERE { ?client ecom:passeCommande ?cmd }
```
Commandes livrées et montants :
```
    PREFIX ecom: <http://www.exemple.org/ontologies/ecommerce#>
    SELECT ?cmd ?montant WHERE { ?cmd ecom:statutCommande "Livree" ; ecom:montantTotal ?montant }
```
Liens externes (DBpedia) :
```
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    SELECT ?externe ?local WHERE { ?externe owl:sameAs ?local }
```

## Remarque
Fuseki n'affiche que les faits écrits dans le fichier. Les déductions du raisonneur (par exemple ClientFidele, ClientActif) s'obtiennent dans Protégé avec HermiT.

## Utilisation dans Protégé
File > Open from URL, puis coller le lien Raw de `ecommerce.owl`.
