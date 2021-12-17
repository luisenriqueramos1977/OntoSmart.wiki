Thus, in order to continue with this subject, and to provide sufficient generalization, it is beneficial to formalize the definition of some scenario that we will possibly find within the application of Onto\textit{Smart}:



## Definition 1
A set of overlapping ontologies is a set of the form 
	
<a href="https://www.codecogs.com/eqnedit.php?latex=O&space;\equiv&space;\{O_{1},O_{2},..,O_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O&space;\equiv&space;\{O_{1},O_{2},..,O_{n}\}" title="O \equiv \{O_{1},O_{2},..,O_{n}\}" /></a>

where any ontology is of the form:

<a href="https://www.codecogs.com/eqnedit.php?latex=O_{i}&space;\equiv&space;\{C,P,I\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O_{i}&space;\equiv&space;\{C,P,I\}" title="O_{i} \equiv \{C,P,I\}" /></a>. 

If C, P and I corresponds to Concepts, Predicates and Instances, then:
	
<a href="https://www.codecogs.com/eqnedit.php?latex=\forall&space;\{(O_{i},&space;O_{j})&space;\in&space;O&space;\}_{i&space;\neq&space;j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\forall&space;\{(O_{i},&space;O_{j})&space;\in&space;O&space;\}_{i&space;\neq&space;j}" title="\forall \{(O_{i}, O_{j}) \in O \}_{i \neq j}" /></a>
	
the following conditions are fulfilled
	
1. <a href="https://www.codecogs.com/eqnedit.php?latex=(C_{i}&space;\cap&space;C_{j})&space;\neq&space;\varnothing" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(C_{i}&space;\cap&space;C_{j})&space;\neq&space;\varnothing" title="(C_{i} \cap C_{j}) \neq \varnothing" /></a>
	
and
	
2. 
<a href="https://www.codecogs.com/eqnedit.php?latex=C_{i}&space;\neq&space;C_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_{i}&space;\neq&space;C_{j}" title="C_{i} \neq C_{j}" /></a>
	


In [Definition 4](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-4) we considered that for any arbitrary set of ontologies, they are overlapping if there are two groups of concepts, those that are equal to each other and those that are not for every pair of ontologies. Otherwise, we would be talking about isolated or redundant sets of ontologies.

Another fundamental aspect in ontology re utilization, and in our methodology, is the requirement of finding ontologies that are able to provide answers to CQ. In this regard, we expect to obtain answers to CQ from the knowledge encoded in the ontology in the form of concepts or their instantiation. Moreover, methodologically speaking, we can consider the process depicted in [OntoSmart Builiding Blocks](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Building-Blocks#ontosmart-building-blocks) as finished, as soon as we find an ontology that provides answers to all the proposed CQ, if any. We formalize this scenario below:


## Definition 2
	
Given an ontology _O_, and a set of competency questions CQ, where  <a href="https://www.codecogs.com/eqnedit.php?latex=CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" title="CQ \equiv \{q_{1},q_{2},..,q_{n}\}" /></a>, both sets are related by means of an answer function _f_. This can be represented as follows:
	
<a href="https://www.codecogs.com/eqnedit.php?latex=f&space;=&space;CQ&space;\rightarrow&space;O" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f&space;=&space;CQ&space;\rightarrow&space;O" title="f = CQ \rightarrow O" /></a>
	
The assignment of the element <a href="https://www.codecogs.com/eqnedit.php?latex=c_{1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{1}" title="c_{1}" /></a> of _O_ by f to an element q_{1} of _CQ_ is denoted by
	
<a href="https://www.codecogs.com/eqnedit.php?latex=f(q_{1})&space;=&space;c_{1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_{1})&space;=&space;c_{1}" title="f(q_{1}) = c_{1}" /></a>
	
We also can define the inverse function <a href="https://www.codecogs.com/eqnedit.php?latex=f^{-1}(c_{n})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f^{-1}(c_{n})" title="f^{-1}(c_{n})" /></a> which represent the set of elements of _O_ which correspond to answer of the queries in _CQ_ such definition is denoted as follows:
	
<a href="https://www.codecogs.com/eqnedit.php?latex=f^{-1}(c_{n})=&space;\{&space;q_{n}&space;\in&space;CQ&space;\mid&space;f(q_{n})=c_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f^{-1}(c_{n})=&space;\{&space;q_{n}&space;\in&space;CQ&space;\mid&space;f(q_{n})=c_{n}\}" title="f^{-1}(c_{n})= \{ q_{n} \in CQ \mid f(q_{n})=c_{n}\}" /></a>
	
	
Moreover, we have to consider the possibility that _O_ provides no answers to a given <a href="https://www.codecogs.com/eqnedit.php?latex=q_{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?q_{n}" title="q_{n}" /></a> in _CQ_. Thus our _O_ set has to be modified as follows <a href="https://www.codecogs.com/eqnedit.php?latex=\tilde{O}&space;\equiv&space;\{O,&space;\phi&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tilde{O}&space;\equiv&space;\{O,&space;\phi&space;\}" title="\tilde{O} \equiv \{O, \phi \}" /></a> where <a href="https://www.codecogs.com/eqnedit.php?latex=\phi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /></a> corresponds to the empty set, that means no answer to the query is provided. With this new set <a href="https://www.codecogs.com/eqnedit.php?latex=\tilde{O}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tilde{O}" title="\tilde{O}" /></a> we can redefine our answer function _f_ as follows:
	
<a href="https://www.codecogs.com/eqnedit.php?latex=f(q_{n})&space;=&space;\{c_{n}&space;if&space;f^{-1}(c_{n})=&space;q_{n}&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_{n})&space;=&space;\{c_{n}&space;if&space;f^{-1}(c_{n})=&space;q_{n}&space;\}" title="f(q_{n}) = \{c_{n} if f^{-1}(c_{n})= q_{n} \}" /></a>
	
	
	
<a href="https://www.codecogs.com/eqnedit.php?latex=\phi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /></a> if there is no <a href="https://www.codecogs.com/eqnedit.php?latex=c_{n}&space;\in&space;O" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{n}&space;\in&space;O" title="c_{n} \in O" /></a> that satisfies the function  <a href="https://www.codecogs.com/eqnedit.php?latex=f^{-1}(c_{n})&space;=&space;q_{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f^{-1}(c_{n})&space;=&space;q_{n}" title="f^{-1}(c_{n}) = q_{n}" /></a> 
	
	
<a href="https://www.codecogs.com/eqnedit.php?latex=f(q_{n})=\begin{cases}&space;c_{n}&space;\quad&space;&\text{if}&space;\,&space;f^{-1}(c_{n})=&space;q_{n}&space;\\&space;\phi&space;\quad&space;&\text{if}&space;\,&space;f^{-1}(c_{n})=&space;0&space;\\&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_{n})=\begin{cases}&space;c_{n}&space;\quad&space;&\text{if}&space;\,&space;f^{-1}(c_{n})=&space;q_{n}&space;\\&space;\phi&space;\quad&space;&\text{if}&space;\,&space;f^{-1}(c_{n})=&space;0&space;\\&space;\end{cases}" title="f(q_{n})=\begin{cases} c_{n} \quad &\text{if} \, f^{-1}(c_{n})= q_{n} \\ \phi \quad &\text{if} \, f^{-1}(c_{n})= 0 \\ \end{cases}" /></a>
	



## Definition 3
	
Given a set of ontologies _O_, a set of competency questions <a href="https://www.codecogs.com/eqnedit.php?latex=Q&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" title="Q \equiv \{q_{1},q_{2},..,q_{n}\}" /></a>, and an answer function  defined as indicated in [Definition 2](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-2), a fully reusable ontology <a href="https://www.codecogs.com/eqnedit.php?latex=o_{r}&space;\in&space;O" target="_blank"><img src="https://latex.codecogs.com/gif.latex?o_{r}&space;\in&space;O" title="o_{r} \in O" /></a> is where:
	
<a href="https://www.codecogs.com/eqnedit.php?latex=\{\forall&space;q_{n}&space;\in&space;CQ&space;\mid&space;\exists&space;c_j&space;:&space;f(q_{n}&space;)=c_j&space;\cap&space;(c_j&space;\in&space;o_r&space;)\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\{\forall&space;q_{n}&space;\in&space;CQ&space;\mid&space;\exists&space;c_j&space;:&space;f(q_{n}&space;)=c_j&space;\cap&space;(c_j&space;\in&space;o_r&space;)\}" title="\{\forall q_{n} \in CQ \mid \exists c_j : f(q_{n} )=c_j \cap (c_j \in o_r )\}" /></a>
	
for all queries _q<sub>n</sub>_  <a href="https://www.codecogs.com/eqnedit.php?latex=q_{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?q_{n}" title="q_{n}" /></a> in _CQ_, there exists a concept <a href="https://www.codecogs.com/eqnedit.php?latex=c_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{j}" title="c_{j}" /></a> that <a href="https://www.codecogs.com/eqnedit.php?latex=f(q_{n}&space;)=c_{j}$&space;($c_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_{n}&space;)=c_{j}$&space;($c_{j}" title="f(q_{n} )=c_{j}$ ($c_{j}" /></a> is the answer to this query <a href="https://www.codecogs.com/eqnedit.php?latex=q_{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?q_{n}" title="q_{n}" /></a>) and (<a href="https://www.codecogs.com/eqnedit.php?latex=c_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{j}" title="c_{j}" /></a> belong to  <a href="https://www.codecogs.com/eqnedit.php?latex=o_r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?o_r" title="o_r" /></a> )
	



The definition above provides us with a mechanism to determine when ontology can be directly used in a given domain. That is when the ontology provides answers to every competency question. This kind of ontology is identified as <a href="https://www.codecogs.com/eqnedit.php?latex=o_{r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?o_{r}" title="o_{r}" /></a>, and finding this type of ontology among a set of arbitrarily selected domain ontologies grants us the possibility of reusing it in the target domain. 

With the notions previously defined it is possible to introduce the next definition:

## Definition 4
(Modular Domain). Given a set of ontologies 
<a href="https://www.codecogs.com/eqnedit.php?latex=O\equiv\{O_{1},O_{2},..," target="_blank"><img src="https://latex.codecogs.com/gif.latex?O\equiv\{O_{1},O_{2},..," title="O\equiv\{O_{1},O_{2},..," /></a>
<a href="https://www.codecogs.com/eqnedit.php?latex=O_{x},O_{y}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O_{x},O_{y}\}" title="O_{x},O_{y}\}" /></a>, a set of competency questions <a href="https://www.codecogs.com/eqnedit.php?latex=CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" title="CQ \equiv \{q_{1},q_{2},..,q_{n}\}" /></a>, a set of concepts <a href="https://www.codecogs.com/eqnedit.php?latex=C&space;\equiv&space;\{c_{1},c_{2},..,c_{j}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C&space;\equiv&space;\{c_{1},c_{2},..,c_{j}\}" title="C \equiv \{c_{1},c_{2},..,c_{j}\}" /></a> and a function  <a href="https://www.codecogs.com/eqnedit.php?latex=f(q_{n}&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_{n}&space;)" title="f(q_{n} )" /></a>, then a modular domain (D) is defined as follows:
	
	
<a href="https://www.codecogs.com/eqnedit.php?latex=D=\{c_j\mid&space;c_j&space;\in&space;o_x&space;\cap&space;c_j&space;\in&space;o_y&space;\cap&space;f(q_{n}&space;)=c_j\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?D=\{c_j\mid&space;c_j&space;\in&space;o_x&space;\cap&space;c_j&space;\in&space;o_y&space;\cap&space;f(q_{n}&space;)=c_j\}" title="D=\{c_j\mid c_j \in o_x \cap c_j \in o_y \cap f(q_{n} )=c_j\}" /></a>
	
a modular domain appears when an arbitrary concept <a href="https://www.codecogs.com/eqnedit.php?latex=c_j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_j" title="c_j" /></a> is found as a member of at least two ontologies o<sub>x</sub> and o<sub>y</sub> and at the same time this concept $c_j$ satisfies the function $f(q_{n} )$. In other words, the concept $c_j$ is the answer to a CQ. 



Example:  
Assume that we have a set of overlapping ontologies <a href="https://www.codecogs.com/eqnedit.php?latex=O\equiv&space;\{o_{1},o_{2}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O\equiv&space;\{o_{1},o_{2}\}" title="O\equiv \{o_{1},o_{2}\}" /></a>, where the sets of concepts <a href="https://www.codecogs.com/eqnedit.php?latex=\{c_{1},c_{2},c_{3}\}&space;\in&space;o_{1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\{c_{1},c_{2},c_{3}\}&space;\in&space;o_{1}" title="\{c_{1},c_{2},c_{3}\} \in o_{1}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\{c_{4},c_{5},c_{6}\}&space;\in&space;o_{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\{c_{4},c_{5},c_{6}\}&space;\in&space;o_{2}" title="\{c_{4},c_{5},c_{6}\} \in o_{2}" /></a>. If we accept that  <a href="https://www.codecogs.com/eqnedit.php?latex=c_{1}=c_{4}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{1}=c_{4}" title="c_{1}=c_{4}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=c_{2}&space;\neq&space;c_{5}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{2}&space;\neq&space;c_{5}" title="c_{2} \neq c_{5}" /></a>, then the set  _O_ corresponds to a set of overlapping ontologies according to [Definition 1](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Formal-Definitions#definition-4). Moreover, let us suppose that there exist a set of queries <a href="https://www.codecogs.com/eqnedit.php?latex=Q&space;\equiv&space;\{q_1,q_2,q_3&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q&space;\equiv&space;\{q_1,q_2,q_3&space;\}" title="Q \equiv \{q_1,q_2,q_3 \}" /></a> and an answer function <a href="https://www.codecogs.com/eqnedit.php?latex=f(q_i&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_i&space;)" title="f(q_i )" /></a>, then a modular domain appears when answers to queries are distributed among ontologies. This fact is expressed as follows:

<a href="https://www.codecogs.com/eqnedit.php?latex=f(q_1&space;)=c_2$&space;and&space;$f(q_2&space;)=c_5$&space;and&space;$f(q_3&space;)=c_1=c_4" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(q_1&space;)=c_2$&space;and&space;$f(q_2&space;)=c_5$&space;and&space;$f(q_3&space;)=c_1=c_4" title="f(q_1 )=c_2$ and $f(q_2 )=c_5$ and $f(q_3 )=c_1=c_4" /></a>