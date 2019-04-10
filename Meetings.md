## Meeting Apr 17 2019

Present:

Agenda:

* Current status and summary
  * Data model
  * Ingestion tools in place
  * User model
* Vizier ingestion issues
  * Non-standard nomenclature parameters and cluster names
* Client API status and requirements
* Interface ideas
* Feature shopping list

## Meeting Jan 30 2019

Present: Eduardo, Timo

Agenda:

* Project requirements
* Goals for Bologna (http://iausymp351.oas.inaf.it/)
* Current data model improvements
* Collaboration tools
* Better name

Minutes:

* Split project into module (+CLI) and Django. Module will interact with DB via API
* Use ADS referencing as unique reference for Refereces Class. 
* Action items:
  * Conceptual design of the data model
  * Use off-the-shelf User model (authentication, etc) 
  * Standardised scripts for data ingestion. Make use of Astroquery and Vizier (requires one-to-many relation  between vizier names and existing DB parameters).
  * For Bologna. Eduardo will submit an extra abstract and contact the LOC/SOC. Goals until then: have a working DB and module to query it via API. User interface can wait. 

* Next meeting Wed Feb 13 17:00 (CET) 




        


