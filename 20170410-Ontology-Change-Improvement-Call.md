**Date**: April 10, 2017

**Attendees**: Brian Lowe, Marijane White, Tatiana Walther, Muhammed Javed, Graham Triggs, Juliane Schneider, Damaris Murry, Christian Hauschke, Dong Joon (DJ) Lee, 

**Goals**: Last time we talked about impact of changes, issues Javed identified, asking sites to run SPARQL queries

Marijane is going to do a terrible job of taking notes today.

Starting off with Javed's list of known issues. https://www.dropbox.com/s/976depqlqrnah65/ontologyErrors.docx?dl=0

Javed: While working on the new ontology documentation/listing tool, realized a number of errors in the ontology

- vivo:dateTime is typed as an Object Property, should be a Datatype Property

Marijane: source of this error is mysterious, not in ISF or in VIVO source code

Javed:
- Membership diagram was wrong, had MembershipRole
- another mistyped property
- OCRe - Ontology of Clinical Research: this does not feel like a core namespace, purl is dead, URIs have changed, some properties no longer exist
- OBO Relation Ontology: has_agent ID has changed
- SKOS: rdfs:labels have changed.  skos:prefLabel is not in VIVO
- VCard: vcard:Telphone is missing?


Marijane:
- Agree that Clinical Research should be pulled out
- Github issues?  
- Extract vivo-core from ISF?  


Javed:
Nobody is using the ISF?


Marijane:


Brian:
yes, no current process, was done once manually in 2013.
why not start with what eagle-i is doing?

Marijane:
- shahim's tools
- ROBOT

Javed:
- so if we extract vivo-core from VIVO-ISF, who decides
- how do you differentiate?

Marijane:
- community - VIVO, eagle-i, openRIF 
-

Christian:
- thank you for explanation of relationship of the projects
- can this be documented?  where to 


Marijane gave a tour of the repositories.  Which one should we use?


Javed:
still have a question about namespaces.  "core" URI


Brian:
- "core" ontology vs domain ontology: it used to be that "core" referred to the entities defined in the http://vivoweb.org/ontology/core# namespace.  The subset of VIVO-ISF that the VIVO software shipped by default was referred to as the "VIVO" ontology, while the actual file served from the http://vivoweb.org/ontology/core URL was the "public" ontology.  

Javed:
agrees with marijane about name changes


Marijane:
ISF is confusing

Brian:
Explains why VIVO-ISF still refers to VIVO:  Originally, the top level -- encompassing both VIVO and eagle-i -- was just supposed to be the "ISF."  But then there was pushback because this name seemed too generic and confusing, and there was concern about not making the CTSAs, who had voted the "VIVO Ontology" as a "standard," feel like things had been fundamentally changed.  So there was pressure to include the VIVO brand name at the top level.


Javed: Question for Graham - where are files saved in the VIVO source code?

Graham: Yes only ontology I work with is in the VIVO source codes





Action items:
* triage the issues in the community repo
* obtain a copy of the eagle-i OWL file
* Compare contents of eagle-i with the public vivo OWL file
* Comparing contents of ontology in the VIVO source code with the public vivo OWL file
* improve documentation on the ISF
* process for keeping ISF up to date
* start figuring out how to extract the vivo domain ontology
* figure out better names for all these things
* Compare extraction approaches: Shahim's owlCL tool vs ROBOT



