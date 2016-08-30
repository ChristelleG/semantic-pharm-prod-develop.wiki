<img src="https://github.com/ChristelleG/semantic-pharm-prod-develop/blob/master/ADDoPT-logo-MAIN-with-text.png" width="150">

*This ontology is being developed as part of the ADDoPT  (Advanced Digital Design of Pharmaceutical Therapeutics) project. ADDoPT is a collaboration instigated by the Medicines Manufacturing Industry Partnership. It is part funded under the Advanced Manufacturing Supply Chain Initiative, a BIS initiative delivered by Finance Birmingham and Birmingham City Council. For more information please see [ADDoPT](https://www.addopt.org/)*

Welcome to the semantic-pharm-prod-develop wiki!

The aim of this repository and wiki, besides sharing the ontology (when ready) to the world, is to get feedback from pharmaceutical product development and ontology communities on the design and features of the pharmaceutical product development ontology. Please do not hesitate to comment and argue any of the design choice make during the building process of the ontology. 

Please use the links on the right (List of ...) to navigate the different terms/categories that are envisaged for inclusion in the ontology. Also have a look at the other pages "Question answering" and "What will NOT be modelised in the ontology and related ontologies".

#Ontology domain

**AIM: To develop an ontology that represents the design and development of new pharmaceutical products (based on the Material Science Tetrahedron)**

Proposed name: The Ontology for Digital Design of Pharmaceutical Therapeutics (ODDoPT)

Pharmaceutical Formulation definition From NCI THesaurus: "A pharmaceutical formulation is the composition of a dosage form, including the characteristics of its raw materials and the operations required to process it." 

##Related ontologies
After a literature search it appears that one ontology related to pharmaceutical engineering has been developed at Purdue university: the [Purdue Ontology for Pharmaceutical Engineering (POPE)](http://link.springer.com/article/10.1007/s12247-010-9081-3) some years ago. Another pre-existing ontology is [OntoCAPE](http://www.avt.rwth-aachen.de/AVT/index.php?id=730&L=1) with a focus on chemistry computer aided process engineering. We will built upon those piece of work and aim at integrating other existing ontologies in the pharmaceutical/chemistry field, namely [ChEBI](http://www.ebi.ac.uk/chebi/), [cheminf](https://github.com/egonw/semanticchemistry) and [chmo](https://github.com/rsc-ontologies/rsc-cmo). We will also aim at using upper-level ontologies that are now well-established in the biomedical ontology communities ([BFO](http://www.obofoundry.org/ontology/bfo.html), [RO](https://github.com/oborel/obo-relations/), [OBI](http://www.obofoundry.org/ontology/obi.html) or [SIO](https://code.google.com/p/semanticscience/wiki/SIO)). We would be glad to hear about any pre-existing ontology that cover the pharmaceutical manufacturing field that we may have over-looked here.


#Ontology Skeleton
The initial idea is to build the ontology around the Material Science Tetrahedron framework
![Material Science Tetrahedron framework](https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/Materials_science_tetrahedron%3Bstructure%2C_processing%2C_performance%2C_and_proprerties.svg/460px-Materials_science_tetrahedron%3Bstructure%2C_processing%2C_performance%2C_and_proprerties.svg.png)

A paper explaining the concept of the material science tetrahedron and relevance to pharmaceutical product development can be found [here](http://www.ncbi.nlm.nih.gov/pubmed/18781623) 

The structure, properties, processing, performance tetrahedron should be reflected at different levels:
      
*       Molecular level
*       Crystal level
*       Particle level
*       Bulk powder level
*       Granular level
*       Finished product level

Another source of inspiration is the [Manufacturing Classification System](http://www.ncbi.nlm.nih.gov/pubmed/25162770) initiative started a few years ago which attempt to capture pharmaceutical knowledge and provide a "_tool to pharmaceutical scientist to rank the feasibility of different processing routes for the manufacture of oral solid dosage forms based on selected properties of the API and needs of the formulation_"
