In this Section we described our proposed methodology shown in Fig. [OntoSmart Building Blocks](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Building-Blocks#ontosmart-building-blocks). Although modularity and heterogeneity are present there, it does not mean they have to be followed, and a network of ontology has to be built. On the contrary, our vision is that the development of a new ontology has to be fully justified, as well as, the development of a network of ontologies. Accordingly, modularity and heterogeneity appear as branches to the main workflow in our proposed methodology. That means, those pathways have to be followed only if certain conditions are fulfilled.

Conversely, in the case of the NeOn methodology, the decision of creating a network of ontologies is mostly based on the ontologist criterion, while in the case of _DOL_, this network is assumed. Besides of this difference, there are some commonalities among these methodologies, which we identified with words, and some areas included in the following figure. 

### Commonalities with NeOn methodology
![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/comparison%20methodologies.png)

The horizontally lined region corresponds to only commonalities among our proposed methodology and NeOn. The short dashed line corresponds to commonalities among _DOL_ and our methodology. Finally, the dotted line area corresponds to commonalities among the three methodologies. Such commonalities are discussed in detail below:  


	
* Scenarios 1 and 2 include the activity of domain specification. Moreover, scenario 1 considers the definition of Competency Questions. 
	
* Re-usability is considered in scenarios 2 and 3 of NeOn, with the difference that the former refers to the search of Non Ontological resources, while the latter refers to the search of ontological resources. In our proposal initially, we do not make any distinction in both kinds of sources, thus we perform a general search. 
	
* Our multi ontology activity has commonalities with scenario 1 of NeON. Although it seems a contradiction to find an activity in an advanced stage of our methodology related to the first scenario of NeON, from our point of view the decision about a multiontology scenario has to be taken after specifying the domain, and finding several related ontologies. In the case of _DOL_, this scenario is assumed. 
	
* Our Hyper_Rel activity is another commonality with NeOn in scenario 5, and _DOL_. In the case of NeOn, They propose two possibilities as we did, but we include Fig. [Modular Ontology](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/modular_patterns.png) as a way to interpret results of this activity, and propose courses of action. 
	
* With the commonality on Modularity, we return to scenario 1, because the ontologist is requested to decide about it in that scenario. As well as in scenario 8, where there is an ontology modularization activity. The fundamental difference in these activities is that we will propose a set of metrics, and modules evaluation. 
	
* In the case of heterogeneity, this scenario is not considered in NeOn, but in  **DOL** it is assumed. By our side, this scenario is considered after doing an axiomatizing analysis. In the Axiomatization, step is where we decide if heterogeneity is needed for our use case.  
	
* A last common aspect among these methodologies is the implementation step, which is a common step in most ontology methodologies. This step implies the formalization of ontologies in a target ontology language. Being different here only that in the NeOn methodology it is not considered the possibility of managing several ontology languages and/or logics. 
	

To summarize the commonalities found among our proposal, _DOL_ and NeOn, some of them correspond to common activities of most ontology development methodologies (e.g. implementation), while the others correspond to activities related to modularity. The main difference remains in the heterogeneity activity, that is, while we (and _DOL_) consider the possibility of several logics and languages, NeOn does not do it. Moreover, our proposal also differs from NeOn in the way we approach the workflow. That means, we provide metrics to decide about when to follow a course of action, while the workflow of NeOn stays on the experience of the ontologist. Additionally, in the case of _DOL_- (<img src="https://latex.codecogs.com/svg.image?\mathcal{E}" title="\mathcal{E}" />)-connections, while they assumed the scenarios, we provide a previous evaluation criterion to decide about following with heterogeneity or not. 


In this section, we proposed a new methodology that integrates two fundamental approaches into Ontological Engineering: modularity and heterogeneity. This methodology begins with a quality assurance procedure that is followed by specific methods to decide whether or not modularity and heterogeneity are required. We provide tools to support the workflow according to the methodology. Furthermore, we introduce some technologies required for implementing the proposed methodology.  In the next section, we will present the results of implementing the described methodology in the domain of manufacturing.


