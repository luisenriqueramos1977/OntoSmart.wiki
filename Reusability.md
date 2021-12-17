The possibility of ontology re utilization is for more than saving time in development, it also imply a higher possibility of interoperability, because implies at least an agreement in terminology. This aspect drove us to present the following task to facilitate reuse within Onto<em>Smart</em>:

* **Finding ontologies related to the target domain**
	
	This task can be carried out in two independent ways.  First obtaining information about related ontologies from documentary sources -- that is, obtaining ontology references from specialized scientific search engines or related document sources, such as specialized books. Second, ontologies can also be obtained from specialized ontology search engines such as [LOV](https://lov.linkeddata.es/dataset/lov/),  [AberOWL](http://aber-owl.net/), and [Ontohub](https://ontohub.org/).
	
* **Quality assurance from the information point of view**
	
	If we find some related ontologies, then we require making a first quality evaluation of them. In this respect, we propose to use the following four metrics or dimensions to measure quality of ontologies (similarly to [[14]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#14)): **verifiability**, meaning that the source and its contents can be verified in the original source; **integrity**, from the ethical point of view, which means that the corresponding license grants the use of the knowledge encoded in our candidate ontology; **timeliness**, that refers to current and valid information -- which requires a timeline of re-utilization concepts as support; and finally **reproducibility**, which means that the ontology is encoded in a way that we can process it through current software tools. We synthesized this criterion in the form of a [General Informational Quality Evaluation Questionnaire](https://github.com/luisenriqueramos1977/OntoSmart). This questionnaire contains a list of items for each dimension, and every item has a value related to the dimension indicating with **1** the best situation, and  with **0** the worst one. 
	For instance, in the case of the **Timeliness** dimension, we considered three possible time spaces for the publication of the ontology, or references to it: less than two years ago, more than two years ago, but less than five years ago, and more than fives years ago. Ontologies published less than two years ago received the highest degree, that is 1; while ontologies published more than five years ago received the worst degree, that is 0.5.	The evaluator of this ontology will have to select a situation where the ontology should be inserted. After evaluating a given ontology, within every one of the four dimensions, those degrees are summed up, and we can give a final degree to the ontology.
	
* **First check of ontologies against requirements**
	
	As soon as we find ontologies and we accept their quality, we proceed to perform a first check against requirements. This stage relies on the implementation of _CQ_ which the chosen ontology has to answer. Competency reasoning tasks can also be included. This step has to be carried out for any ontology found in previous steps, and considering the availability of query tools for the ontology implementation language. Given that in our previous quality control, we included the _reproducibility_ variable, at this stage such requirements must already be granted. 
	
	To apply _CQ_´s in the selected ontologies we followed a process similar to the one proposed by [[24]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#24) for performing automatic questions answering using Semantic Web Technologies. Those specific steps are listed bellow:
	
	
		1. To identify entities, properties, actions (verbs) and classes in _CQ_. 
		
		2. To identify possible query patterns. 
		
		3. To build queries according to patterns.
		
		4. To apply queries to ontologies. 
		
		5. To tabulate and graph results.
	
	
	
	After following the steps indicated above in the set of preselected ontologies, we can tabulate them in order to assess ontology performance. If we find any ontology which provides answers to all _CQ_, then we can proceed to consider that ontology for use and continue with the evaluation of the system implemented. This scenario would corresponds to a full reusable ontology as define in [Definition 3](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-3). Finding partial answers to queries will require the development of ontologies, but finding distributed answers throughout ontologies means that hyper relations may be beneficial, but they have to be found by another procedure. We formalized this scenario in [Definition 4](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-4). 
	
