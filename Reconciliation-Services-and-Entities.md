
The BookReconciler supports a number of external services to reconcile book titles to data. But exactly what is being reconciled varies based on the service. Some services have a very strong Work entity we can reconcile against, for example Wikidata. Other systems have more granular Work entities that can be aggregated and some systems don't have Work entities at all. To work best with those systems without a very strict Work entity BookReconciler "clusters" results together into a temporary Work entity. Here are the services and how they behave:

Cluster Behavior:
* id.loc.gov: There are granular Work entities used for cataloging. 
* Google Books: There is not really a Work entity, BookReconciler clusters results into one Work
* Worldcat: There are Work identifiers but they are fairly granular, BookReconciler clusters results into one Work cluster
* HathiTrust: No Work entity, BookReconciler clusters results into one Work cluster

Work Entity Behavior:
* VIAF - Title: One-to-one relationship from your title to the VIAF record 
* Wikidata - Title: One-to-one relationship from your title to the Wikidata Qid record 
* Open Library - Title: One-to-one relationship from your title to the OpenLibrary Work record 


