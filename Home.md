# Presentation

Onto<em>Smart</em> is a methodology for ontology development. Its core aim and scope is reutilization, ontology networking and the development of hetereogenous (logic) ontology networks when neccesary.

# Justification

Since its begining todate, Ontologies as software artifacts, an Ontology Engineering, as the discipline characterized as the systematic development of ontologies, have evolved considerable. Making Ontology development process a high complex task. 

Ontologies went to be: "the specification of a conceptualization" [[45]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#45), to a complex hierarchical structure where the Uper Level Ontology (ULO) stands out as the interoperability artifact by excellence [44](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#45)(Gomez Perez).  

Languages for the development of ontologies also evolved together with this discipline. Going from FOL based languages, like Commom Logic (CL), to RDF and OWL (a DL based language). Today almost all projects where ontologies are used, choose RDF/OWL to develop their ontologies.

Of course, given the complexity of the Ontology development process, and the necesity of a systematic development, many methdologies for Ontologies develoment have been proposed to date.  The Methontology (gomez perez) is the first we want to mention, given that this is one of the earlier efforts to systematize the ontology development process. In the Methontology ontology is aimmed at being developed from scratch using different sources of data, and its proponents provided a set of defined steps and criterias to go across its workflow. Besides of the relevance of the Methontology, todate there is a large amount of ontologies developed, and more recently the issue is not only Ontology development but to materialize its promised of reutilization. 

This issue of many Ontologies representing the same domain, sometimes in contradictory way (citation needed), same as Ontologies becoming very large to be maneagable, made appear other approaches and methodologies. Neon Methodology (gomez perez) and E-connections (kutz) are some of those. In the case of Neon Methodology its aim is at reutilization of existing Ontologies, and creation of modules that should be integrated in a new one Ontology, while in E-connections its aim at extending one ontology writen in a low expressive language, beyond its expresiveness limitation, in order to satisfy certain requirement.

Here we want to remark the variable **expresiveness**. In Ontology Engineering we have to deal with the ambivalence of **expresiveness** and **decidability**. That means, on the one hand, while FOL is highly expresivess, it is low decidable. Meanwhile, on the other hand OWL is a high decidable Ontology Language, but low expressive. 

Going into details of expresiveness, OWL, one of the most used ontology language has a very limited expresiveness, in order to grand decidability in a reasonable time. That means, for instance, that with OWL we only can represent binary relations. There are some patters to overcome this issue in practical ways, but this is a fundamental limitations to take in account. Moreover, OWL supports transitive or irreflexible relations, but not both simultaneously.  As a consequence of this inference about parthood relations and ordering can not be performed. Finally, given that OWL is based in monotonic logic, no reasoning that implies consecutive changes in the Knowledge Base (KB) can be performed. 

Having in mind the limitations of OWL we can retake Neon and E-connections, to say that Neon does not provide a mechanism to deal with OWL limitations, and that E-connections provides a framework to extend an OWL ontology to a FOL based language, but it does not provide a criteria to go from the requirements of a user toward a network of ontologies or hyperontology (bateman). 

There are other aspects that we will discuss later, regarding this methodologies, but the aspects mentioned in the previous paragraph are the basemen to propose Onto<em>Smart</em>, as a methodology that let us go from the users' requirements to the development of an ontology or network of ontologies toward the inclusion of a more expresive (hetereogenous logics) when neccesary.

In next Section we will introduce the main Building Blocks of Onto<em>Smart</em>.

[Building Blocks](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Building-Blocks)


#




