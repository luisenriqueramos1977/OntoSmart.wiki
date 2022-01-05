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