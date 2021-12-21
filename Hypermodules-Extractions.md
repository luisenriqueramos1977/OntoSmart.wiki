Modularity, as a previous step to hyper ontology, can be pursued as an alternative to the **ULO** approach, intending to enable maintenance, publication, validation and processing of ontologies [[26]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#26). We can distinguish two main modularity approaches from each other in the literature. The former corresponds to the division of a large ontology into modules, thus rendering such an ontology to be more manageable, and the latter corresponds to the generation of small modules from links between some collections of ontologies in a storage.  Defining so-called ‘hyperlinks’ between ontologies is intended to enable the interconnection of related ontologies, but without merging the logical content of those ontologies. This last approach was introduced above  as _Hyperontology_ in Subsection [Reusability](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Reusability). 

In addition to mappings between concepts that are considered equivalent, which is the foundation of hyper ontological networks, we argue that the identification and consideration of subsumption relations   between equivalent concepts in this _Hyperontology_ will allow us to identify _hyper modules_. 

We define Hyper modules as identified sets of concepts that constitute commonalities in a network of ontologies. According to Fig. [Hypermodule Structure](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/hypermodule_structure.jpg), given a network of ontologies _O<sub>1</sub>_, _O<sub>2</sub>_, _O<sub>n</sub>_, a hyper module is bounded by mapped  root concepts (_C<sub>r</sub>_) and a set of mapped leaf concepts (_C<sub>1</sub>_), which are connected by subsumption arcs, providing a path from root to leaf concepts. Then the  concepts involved in such hyper modules are those with  mappings  (_m<sub>1</sub>_, _m<sub>2</sub>_, _m<sub>3</sub>_, _m<sub>n</sub>_) and the quality of such modules is given by the number of mapped concepts and the distance (_d<sub>i,j</sub>_) that separates root and leaf concepts. This quality level can be understood as the more hyper mapped concepts we find in an hyper module, the more ontological related is this section (hyper module) of these ontologies.

![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/hypermodule_structure.jpg)



Given that in the previous paragraphs we defined the required terminology, below, with **Algorithm 1** and **Algorithm 2**, we describe the recommended procedure to generate our hyper modules: 


* Procedure 1 of **Algorithm 1**, **preprocess_repository**, is carried out on the ontology repository.  There, ontologies are paired and sent to **Matching** procedure.
	
* Procedure 2 of **Algorithm 1**,  **Matching**, consists in  mapping a pair of ontologies in order to find out similarity of concepts. Mappings that fill this requirement (_mt = true_) are stored in a **hypermatching_record**. These mappings are not definitive and require a user check; this is done in next procedure.
	
* Procedure 3 of **Algorithm 1**, _clean_hypermatching_record_, consists in presenting the set of mappings obtained by the automatic procedure to an expert for validating them. Mappings considered as valid by experts are held in the data set, the others are removed.

Because our intend was to confirm the existence of an **ULO**. Consequently, below we describe **Algorithm 2** to get our hyper modules, if any. 


* The first step of Procedure **ComputeHyperModule** of Algorithm 2, consists of processing _Hypermatching_record_ to generate hyper modules. First we have to detect _mono_modules_. These are individual concepts that are hyper mapped, but they are not connected to any leaf concepts by means of subsumption arcs. If we find some of these, we store them in a _mono_module_record_, which maintains these concepts and a reference to their mappings. 
	
* Else, the hyper mapped evaluated concept must be connected to some leaf concepts, then the reference is instead stored in the _multi_module_record_.  
	
* Afterwards, bounds are set for these modules, by identifying _hyper_root_ and _hyper_leaf_ concepts.
	
* With this information it is possible to group sets of concepts which are bounded by upper bounds and lower bounds. This is executed by the _set_hyper_module_ procedure, which consequently generates hyper modules as required.


### algorithm1
```
Pseudo Code for Hyper-Modularization
Procedure Preprocessing(O_1,O_2) Comment{Preprocessing Repository} 
          ForAll  O_1 not = O_2 
              MATCHING(O_1,O_2)
	  EndFor
EndProcedure Comment{End of preprocessing}
		
Procedure Matching(a,b) Comment{Matching every pair of ontologies in repository} 
		mapping = Yam++(O_1,O_2)
		C_1=ExtractConceptFrom(O_1)
		C_2=ExtractConceptFrom(O_2) 
		mt=matching(C_1,C_2) Comment{Evaluates if matching is true} 
		If(mt)
		     CreateHyperMatchingRecord H_r
		     StoreinHyperMatchingRecord(C_1,C_2,H_r)
		EndIf
		EndProcedure Comment{End of Matching}
		
Procedure CleanHyperMatchingRecord(H_r) 
     For r gets 0 to n 
          ExpertValidate(H_r)
		If ExpertValidate(H_r) = FALSE
		     DeleteHyperMatchingRecord(H_r)
		Else
		     r=r+1
		    Continue      
		EndIf
     EndFor
     EndProcedure Comment{End of CleanHyperMatchingRecord}
     Hypersubsummed = GetSubsummedwithHypermapping(C_1,C_2)
```	


### algorithm2
```
Pseudo Code for Compute Hyper Module
Procedure ComputeHyperModule(H_r)
     For r gets 0 to n
          GetMatchingConcept(C_1,C_2)
	  Hypersubsummed = GetSubsummedwithHyperMapping(C_1,C_2)
          Hypersubsummer = GetSubsummerwithHyperMapping(C_1,C_2
	  If Hypersubsummed AND Hypersubsummer = 0
	       MonoModuleRecord(C_1,C_2,H_r)
          Else
	       StoreMultiModuleRecord(C_1,C_2,H_r)
	  EndIf
     EndFor
     Comment{End of for getting mono-module and multi-modules}
     For r gets 0 to n
          GetMultimuduleRecord(C_n)
	  If C_n SubsummesSomeC = TRUE AND  C_n SubsummedbySomeC = FALSE
	       UpperBound(C_n,H_r)
	  Else
               If C_n SubsummesSomeC = FALSE AND C_n SubsummedbySomeC = TRUE
	            LowerBound(C_n,H_r)
	       EndIf
	  EndIf
	  SetHyperModule(UpperBound (C_n),LowerBound(C_n), MultimoduleRecord,H_r)
      EndFor
EndProcedure
```	


With regards to the previous described Algorithms, in the related literature we found a similar algorithm proposed by [[37]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#37) to generate hyper modules from a multi-ontology environment. Comparatively [Algorithm 1](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Hypermodules-Extractions#algorithm1) and [Algorithm 2](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Hypermodules-Extractions#algorithm1), presented here as part of our proposal for this part of the whole methodology, differ from their work in that we include:

* A validation procedure by an expert
* Generation of two types of hyper modules, and that the creation of such modules is based on a closure procedure that includes the identification of root and leaf nodes or concepts. 
* Some metrics of hyper module quality are included to provide the Ontological Engineer with tools to evaluate the resulting modules. 
	 
Additionally, we provide a quality metric mechanism for hyper modules applying the following metrics and criteria:

### Module Quality (MQ)
<a href="https://www.codecogs.com/eqnedit.php?latex=MQ=\frac{\sum_{j=1}^{P_{i,j}}&space;N_{C_{h}&space;\in&space;C_{m}}&space;}&space;{\sum_{k=1}^{P_{i,j}}&space;N_{C_{&space;\in&space;C_{m}}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?MQ=\frac{\sum_{j=1}^{P_{i,j}}&space;N_{C_{h}&space;\in&space;C_{m}}&space;}&space;{\sum_{k=1}^{P_{i,j}}&space;N_{C_{&space;\in&space;C_{m}}}}" title="MQ=\frac{\sum_{j=1}^{P_{i,j}} N_{C_{h} \in C_{m}} } {\sum_{k=1}^{P_{i,j}} N_{C_{ \in C_{m}}}}" /></a>


Where _MQ_ sizes the quality of the module under evaluation, _P<sub>i,j</sub>_  corresponds to a given subsumption arc where a hyper mapped   concept of a hyper module is present; furthermore <a href="https://www.codecogs.com/eqnedit.php?latex=N_{C\in&space;C_{m}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{C\in&space;C_{m}}" title="N_{C\in C_{m}}" /></a> corresponds to the number of all concepts that are subsumed by _C<sub>m</sub>_, and <a href="https://www.codecogs.com/eqnedit.php?latex=N_{Ch&space;\in&space;C_{m}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{Ch&space;\in&space;C_{m}}" title="N_{Ch \in C_{m}}" /></a> corresponds to the number of those concepts that are equally subsumed by _C<sub>m</sub>_, but have hyper mappings to some other ontology. The formula returns a value between 0 and 1, indicating from the many concepts in a given module generated among a pair of ontologies,what proportion is related to any other arbitrary ontology. In this case the higher the value, more related the module to third ontologies, the better the quality. An hyper module with _MQ = 0_ indicates this module must be evaluated as  _mono_module_ instead of _multi_module_.

We also want to measure the distribution level of a concept _C<sub>n</sub>_ in a Section of the hyper mapped network and the same concept _C<sub>hs</sub>_ in the total network. The greater presence of the given concept in both cases, the better it is. For this metric we define the following sets:


* For each ontology _O<sub>h</sub>_, the set of nodes <a href="https://www.codecogs.com/eqnedit.php?latex=C_{hs}&space;\in&space;O_{h}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{hs}&space;\in&space;O_{h}" title="C_{hs} \in O_{h}" /></a> which are subsumed by a mapped concept.
	
* _N<sub>O<sub>d</sub></sub>_ corresponds to the number of all  ontologies _O<sub>d</sub>_ of the domain under study.
	
* _N<sub>O<sub>b</sub></sub>_  corresponds to the number of   ontologies of the domain under study which have a mapped concept <a href="https://www.codecogs.com/eqnedit.php?latex=O_{b}&space;\leq&space;\&space;O_{d}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O_{b}&space;\leq&space;\&space;O_{d}" title="O_{b} \leq \ O_{d}" /></a>.
	

The sets defined above let us create two regions in the network of ontologies. One inner most formed by the concepts of a given hyper-module, and one outermost formed by the concepts that are not directly mapped in the hyper-module, but that belong to the other ontologies in the domain. Fig.  [Domain and Boundaries](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Hypermodules-Extractions#domain-and-boundaries) illustrates this scenario. 

### Domain and Boundaries
![Domian and Boundary](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/domain_boundary.jpg)


In this case we are interested to know how many times a concept appears in the hyper module, and to how many concepts out of the hyper module is linked. In the more ontologies the concept is present, the strengthen the concept will be. That means there is more possibilities to use this concept for interoperability. We name to this relation **Strength**. This strength comes from the possibility to provide interoperability is these regions. There is one strength related to the hyper module itself, which we call it **BS**, and there is another related to the network of ontologies, which we call it **DS**. After defining the sets, and describe the intuitions we can then formalized these metrics as follows:

### Bounded Strength:
<a href="https://www.codecogs.com/eqnedit.php?latex=BS&space;=&space;\dfrac{N_{C_{hs}\in&space;O_{h}}}{N_{O_{d}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?BS&space;=&space;\dfrac{N_{C_{hs}\in&space;O_{h}}}{N_{O_{d}}}" title="BS = \dfrac{N_{C_{hs}\in O_{h}}}{N_{O_{d}}}" /></a>
	
Where <a href="https://www.codecogs.com/eqnedit.php?latex=N_{C_{hs}\in&space;O_{h}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{C_{hs}\in&space;O_{h}}" title="N_{C_{hs}\in O_{h}}" /></a>  corresponds to the number of times that a concept of a hyper module appears in the network of ontologies and  _N<sub>O<sub>d</sub></sub>_ was defined above.  
	
	
### Domain Strength
<a href="https://www.codecogs.com/eqnedit.php?latex=DS&space;=&space;\dfrac{N_{C_{hs}\in&space;O_{h}}}{N_{O_{b}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?DS&space;=&space;\dfrac{N_{C_{hs}\in&space;O_{h}}}{N_{O_{b}}}" title="DS = \dfrac{N_{C_{hs}\in O_{h}}}{N_{O_{b}}}" /></a>
	
Where <a href="https://www.codecogs.com/eqnedit.php?latex=N_{C_{hs}\in&space;O_{h}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_{C_{hs}\in&space;O_{h}}" title="N_{C_{hs}\in O_{h}}" /></a> and _N<sub>O<sub>b</sub></sub> were explained for the previous metric. 
	

Thus, the following measurement function M was implemented:

_M=〈D,S,mp〉_

Where:

<a href="https://www.codecogs.com/eqnedit.php?latex=\langle&space;D&space;\rangle&space;=Dimension" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\langle&space;D&space;\rangle&space;=Dimension" title="\langle D \rangle =Dimension" /></a> is the graph property   we want  to measure, e.g depth, breath or deployment. 

<a href="https://www.codecogs.com/eqnedit.php?latex=\langle&space;S_{x}&space;\rangle" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\langle&space;S_{x}&space;\rangle" title="\langle S_{x} \rangle" /></a> = _Set of graph elements_ is the collection of elements  in the _x_ graph, those elements correspond to nodes or arcs. In ontology, these elements can define instances or “is a” arcs.  _x_ corresponds to the type of graph   or ontology we are considering, these can be source, upper or target ontology. 

<a href="https://www.codecogs.com/eqnedit.php?latex=\langle&space;mp&space;\rangle" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\langle&space;mp&space;\rangle" title="\langle mp \rangle" /></a> = _Measurement procedure_ is the procedure followed to perform the measurement of the given dimension. 


When applying a measurement procedure _mp_ to obtain a value of the dimension _D_ over a set _S_ of graph elements, we obtain  the  value of _M_:

<a href="https://www.codecogs.com/eqnedit.php?latex=mp_{D,S}&space;\longrightarrow&space;m&space;\in&space;R" target="_blank"><img src="https://latex.codecogs.com/gif.latex?mp_{D,S}&space;\longrightarrow&space;m&space;\in&space;R" title="mp_{D,S} \longrightarrow m \in R" /></a>

In contrast to the approach of [[27]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#27), which was proposed for the evaluation of individual ontologies, we define several measurement sets. That is a multi-ontology environment from where several modules can be obtained. Those sets were: 

* The set of upper nodes<a href="https://www.codecogs.com/eqnedit.php?latex=C_{u}&space;\in&space;O_{u}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{u}&space;\in&space;O_{u}" title="C_{u} \in O_{u}" /></a>, where upper nodes are those concepts of the upper ontology that are  mapped to <a href="https://www.codecogs.com/eqnedit.php?latex=C_{s}&space;\in&space;O_{s}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{s}&space;\in&space;O_{s}" title="C_{s} \in O_{s}" /></a> in the source ontology and  <a href="https://www.codecogs.com/eqnedit.php?latex=C_{t}&space;\in&space;O_{t}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{t}&space;\in&space;O_{t}" title="C_{t} \in O_{t}" /></a>, in the target ontology.
	
* The set of source nodes <a href="https://www.codecogs.com/eqnedit.php?latex=C_{s}&space;\in&space;O_{s}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{s}&space;\in&space;O_{s}" title="C_{s} \in O_{s}" /></a>, where source nodes correspond to those which are  mapped to a set of upper nodes in _O<sub>u</sub>_. 
	
* The set of target nodes <a href="https://www.codecogs.com/eqnedit.php?latex=C_{t}&space;\in&space;O_{t}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{t}&space;\in&space;O_{t}" title="C_{t} \in O_{t}" /></a>, where target nodes correspond to those which have positive mappings  to a set of upper nodes of _O<sub>u</sub>_. 
	
* The set of deployed nodes <a href="https://www.codecogs.com/eqnedit.php?latex=DEPC_{j&space;\in&space;O{x}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?DEPC_{j&space;\in&space;O{x}}" title="DEPC_{j \in O{x}}" /></a>, connected to the same positive mapped node (concepts) _C<sub>j</sub>_in an ontology _O<sub>x</sub>_, which can be source or target ontology.
	
* The set of mappings _MP_ where _MP_ groups sequences of directly mapped concepts from independent ontologies starting in the source concept  <a href="https://www.codecogs.com/eqnedit.php?latex=C_{u}&space;\in&space;O_{u}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{u}&space;\in&space;O_{u}" title="C_{u} \in O_{u}" /></a> and ending in a target concept <a href="https://www.codecogs.com/eqnedit.php?latex=C_{t}&space;\in&space;O_{t}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{t}&space;\in&space;O_{t}" title="C_{t} \in O_{t}" /></a>. 
	
* The set of deployment levels (depth) _LD_, where a deployment level is measured from a mapped  concept, either source or target or to the leaf concept. That is, the number of branches that start in the mapped concept and end in the leaf concept. In Fig. [Average C Deployment](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/average_c_deployment.jpg) we measure deployment level in _C<sub>t</sub>_ and  _C<sub>s</sub>_,  nor in _C<sub>u</sub>_. 


With the definition of the terminology depicted above, we can proceed to propose the following metrics in order to determine when an ontology is upper level. 

Deployment Measures:
This metric is illustrated in Fig. [Average C Deployment](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/average_c_deployment.jpg). It indicates how new concepts derive from a mapped concept   which serves as root, either source or target. This measurement provides a numeric relation between the number of mappings present in the ontology, and the number of concepts that are derived from the mapped concept which serves as root. This indicates how many newer concepts arise among mappings, giving us an idea of growth within the mapping instances. 
	
The following were the specific deployment measurements used in our evaluation:
	

### Average _C<sub>x</sub>_ Deployment:
		
		
<a href="https://www.codecogs.com/eqnedit.php?latex=ADC_{x}&space;=&space;\frac{1}{N_{MP(C_{x})}}&space;\sum_{j=1}^{N_{MP(C_{x})}}&space;DEPC_{j}&space;\in&space;O_{x}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?ADC_{x}&space;=&space;\frac{1}{N_{MP(C_{x})}}&space;\sum_{j=1}^{N_{MP(C_{x})}}&space;DEPC_{j}&space;\in&space;O_{x}" title="ADC_{x} = \frac{1}{N_{MP(C_{x})}} \sum_{j=1}^{N_{MP(C_{x})}} DEPC_{j} \in O_{x}" /></a>
		
Where _O<sub>x</sub>_ corresponds to an ontology, of kind _x_ either source or target, _C<sub>x</sub>_ refers to a given concept in one of those graphs or ontologies, and <a href="https://www.codecogs.com/eqnedit.php?latex={N_{MP(C_{x})}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{N_{MP(C_{x})}}" title="{N_{MP(C_{x})}}" /></a> represents the numbers of mappings from source to target ontologies. In  Fig. [Average C Deployment](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/average_c_deployment.jpg) we provide an example of this metric, there are ontologies (_O<sub>x<sub>1</sub></sub>_ and _O<sub>x<sub>2</sub></sub>_)  mapped to an Upper ontology _O<sub>u</sub>_. The mapping obtains one concept in each ontology, both ontologies are identified with an “_x_” subscript because ontology can be a source or a target. There are also 2 sets of deployed nodes, those are _DEPC<sub>1</sub>_ and _DEPC<sub>2</sub>_.

### Average C Deployment

![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/average_c_deployment.jpg)
		
Besides obtaining a relation between deployed nodes and mapping, we also considered it necessary to measure the average of concept mappings per ontology <a href="https://www.codecogs.com/eqnedit.php?latex=MP(O_{x})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?MP(O_{x})" title="MP(O_{x})" /></a> in source or target ontology. For this we introduce the following metric:
		
		
### Average Source Target (AST)
		
<a href="https://www.codecogs.com/eqnedit.php?latex=AST&space;=&space;\frac{N_{MP(O_{x})}}{N_{O_{s,t}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?AST&space;=&space;\frac{N_{MP(O_{x})}}{N_{O_{s,t}}}" title="AST = \frac{N_{MP(O_{x})}}{N_{O_{s,t}}}" /></a>
		
Where _AST_ provides the average of mappings distributed among source and target ontology for a given upper ontology. 
		
Within this specific procedure we continue with our methodology proposed in Onto<em>Smart</em> [Building Blocks](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Building-Blocks#ontosmart-building-blocks), specifically in the _Hyper-Rel_ and _Modularity_ activities. 


In the next Building Block description, we will discuss the Axiomatization requirements. 
