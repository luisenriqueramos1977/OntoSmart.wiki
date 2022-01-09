The possibility of ontology re-utilization is for more than saving time in development, it also implies a higher possibility of interoperability, because implies at least an agreement in terminology. This aspect drove us to present the following task to facilitate reuse within Onto<em>Smart</em>:

### Finding ontologies related to the target domain
	
This task can be carried out in two independent ways.  First obtaining information about related ontologies from documentary sources -- that is, obtaining ontology references from specialized scientific search engines or related document sources, such as specialized books. Second, ontologies can also be obtained from specialized ontology search engines such as [LOV](https://lov.linkeddata.es/dataset/lov/),  [AberOWL](http://aber-owl.net/), and [Ontohub](https://ontohub.org/).
	
### Quality assurance from the information point of view
	
If we find some related ontologies, then we require making a first quality evaluation of them. In this respect, we propose to use the following four metrics or dimensions to measure the quality of ontologies (similarly to [[14]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#14)): **verifiability**, meaning that the source and its contents can be verified in the original source; **integrity**, from the ethical point of view, which means that the corresponding license grants the use of the knowledge encoded in our candidate ontology; **timeliness**, that refers to current and valid information -- which requires a timeline of re-utilization concepts as support; and finally **reproducibility**, which means that the ontology is encoded in a way that we can process it through current software tools. We synthesized this criterion in the form of a [General Informational Quality Evaluation Questionnaire](https://github.com/luisenriqueramos1977/OntoSmart/wiki/General-Informational-Quality-Evaluation-Questionnaire). This questionnaire contains a list of items for each dimension, and every item has a value related to the dimension indicating with **1** the best situation, and with **0** the worst one. 
For instance, in the case of the **Timeliness** dimension, we considered three possible time spaces for the publication of the ontology, or references to it: less than two years ago, more than two years ago, but less than five years ago, and more than fives years ago. Ontologies published less than two years ago received the highest degree, that is 1; while ontologies published more than five years ago received the worst degree, that is 0.5.	The evaluator of this ontology will have to select a situation where the ontology should be inserted. After evaluating a given ontology, within every one of the four dimensions, those degrees are summed up, and we can give a final degree to the ontology.
	
### First check of ontologies against requirements
	
As soon as we find ontologies and we accept their quality, we proceed to perform the first check against requirements. This stage relies on the implementation of _CQ_ which the chosen ontology has to answer. Competency reasoning tasks can also be included. This step has to be carried out for any ontology found in previous steps, and consider the availability of query tools for the ontology implementation language. Given that in our previous quality control, we included the _reproducibility_ variable, at this stage such requirements must already be granted. 
	
To apply _CQ´s_ in the selected ontologies we followed a process similar to the one proposed by [[24]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#24) for performing automatic questions answering using Semantic Web Technologies. Those specific steps are listed below:
	
	
1. To identify entities, properties, actions (verbs), and classes in _CQ_. 
		
2. To identify possible query patterns. 
		
3. To build queries according to patterns.
		
4. To apply queries to ontologies. 
		
5. To tabulate and graph results.
	
	
	After following the steps indicated above in the set of preselected ontologies, we can tabulate them in order to assess ontology performance. If we find any ontology which provides answers to all _CQ_, then we can proceed to consider that ontology for use and continue with the evaluation of the system implemented. This scenario would correspond to a full reusable ontology as defined in [Definition 3](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-3). Finding partial answers to queries will require the development of ontologies, but finding distributed answers throughout ontologies means that hyper relations may be beneficial, but they have to be found by another procedure. We formalized this scenario in [Definition 4](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-4). 

From the above-described scenario we have the following possible outcomes (patterns): 

1. To find a fully reusable ontology is an ideal situation, **full reuse**.
2. To require a development from scratch, **full creation**; 
3. To develop an ontology using parts of others, **partial reuse**.
4. To extract modules in order to reuse ontologies, **modularity**.
5. To define hype-relations along with networks of ontologies (**hyper-ontology**).
6. To require heterogeneous logics for modeling our use case, **heterogeneity**.


The application of the first outcome (**full reuse**) indicates that the previous activities were properly performed, and that at proceeding directly to implementation we save resources. The second outcome (**full creation**) could indicate that the previous activities were not properly performed; this last case will be confirmed if in the development process of the new ontology we find references to related ontologies. Such references will force us to return to the previous prematurely terminated activity. The third outcome (**partial reuse**) means we have found previously developed ontologies, but they do not entirely fulfill our requirements, so we will have to generate a new one by using other(s) as input(s) or re-edit the existing ontology in order to make one of them appropriate for the current requirements. Another possibility is to have several ontologies, where each one makes certain contributions to modeling the domain. This outcome is known as (**modularity**). Here we want to remark that modularity is an Ontology Engineering approach initially proposed as a means for facilitating large ontology reuse. In our case, we consider the possibility of finding modules from previously and independently developed ontologies.   

The next outcome (hyper-ontology) is the main frame of our study. It means we intend to demonstrate, with the application of our methodology, in a set of properly selected, but independently developed ontologies, that we can find certain levels of the relation between them. The foundation of such an assertion is the existence of several ontologies which aim at modeling similar or related domains. Some of these ontologies have the capacity of modeling common sense and basic knowledge -- for instance: time, units, space, and mereology ontologies. Furthermore, there are several ontologies that model the same domain from different views and abstraction levels. The last outcome covers the necessity of a heterogeneous layer in our methodology.

To analyze the fourth outcome, just mentioned above (modularity), we require:

* Ontologies related to a common domain as input.
* A software tool for mapping and merging ontologies.

	
