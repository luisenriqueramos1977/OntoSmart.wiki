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
	
Given an ontology _O_, and a set of competency questions CQ, where  <a href="https://www.codecogs.com/eqnedit.php?latex=CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?CQ&space;\equiv&space;\{q_{1},q_{2},..,q_{n}\}" title="CQ \equiv \{q_{1},q_{2},..,q_{n}\}" /></a>, both sets are related by means of an answer function $f$. This can be represented as follows:
	
f = CQ \textrightarrow O 
	
The assignment of the element $c_{1}$ of $O$ by f to an element $q_{1}$ of $CQ$ is denoted by
	
$f(q_{1}) = c_{1}$
	
We also can define the inverse function $f^{-1}(c_{n})$ which represent the set of elements of $O$ which correspond to answer of the queries in $CQ$ such definition is denoted as follows:
	
$f^{-1}(c_{n})= \{ q_{n} \in CQ \mid f(q_{n})=c_{n}\}$
	
	
Moreover, we have to consider the possibility that O provides no answers to a given $q_{n}$ in $CQ$. Thus our $O$ set has to be modified as follows $\tilde{O} \equiv \{O, \phi \}$ where $\phi$ corresponds to the empty set, that means no answer to the query is provided. With this new set $\tilde{O}$ we can redefine our answer function $f$ as follows:
	
$f(q_{n}) =  \{c_{n} if   f^{-1}(c_{n})= q_{n} \}$
	
	
	
$\phi$ if there is no $c_{n} \in O$ that satisfies the function  $f^{-1}(c_{n}) = q_{n}$ 
	
	\begin{equation*}
		f(q_{n})=\begin{cases}
			c_{n}  \quad &\text{if} \, f^{-1}(c_{n})= q_{n} \\
			\phi \quad &\text{if} \, f^{-1}(c_{n})= 0 \\
		\end{cases}
	\end{equation*}
	
	



## Definition 3
	
Given a set of ontologies $O$, a set of competency questions $Q \equiv \{q_{1},q_{2},..,q_{n}\}$, and an answer function  defined as indicated in Definition \ref{def4.2}, a fully reusable ontology $o_{r} \in O$ is where:
	
$\{\forall q_{n} \in CQ \mid  \exists c_j : f(q_{n} )=c_j \cap (c_j \in o_r )\}$
	
for all queries $q_{n}$ in CQ, there exists a concept $c_{j}$ that $f(q_{n} )=c_{j}$ ($c_{j}$ is the answer to this query $q_{n}$) and ($c_{j}$ belong to  $o_r$ )
	



The definition above provides us with a mechanism to determine when ontology can be directly used in a given domain. That is when the ontology provides answers to every competency question. This kind of ontology is identified as $o_{r}$, and finding this type of ontology among a set of arbitrarily selected domain ontologies grants us the possibility of reusing it in the target domain. 

With the notions previously defined it is possible to introduce the next definition:

## Definition 4
(Modular Domain). Given a set of ontologies 
$O\equiv\{O_{1},O_{2},..,$
$O_{x},O_{y}\}$, a set of competency questions $CQ \equiv \{q_{1},q_{2},..,q_{n}\}$, a set of concepts $C \equiv \{c_{1},c_{2},..,c_{j}\}$ and a function  $f(q_{n} )$, then a modular domain (D) is defined as follows:
	
	
$D=\{c_j\mid c_j \in o_x  \cap c_j \in o_y \cap f(q_{n} )=c_j\}$
	
a modular domain appears when an arbitrary concept $c_j$ is found as a member of at least two ontologies $o_x$ and $o_y$ and at the same time this concept $c_j$ satisfies the function $f(q_{n} )$. In other words, the concept $c_j$ is the answer to a CQ. 



Example:  
Assume that we have a set of overlapping ontologies $O\equiv \{o_{1},o_{2}\}$, where the sets of concepts $\{c_{1},c_{2},c_{3}\} \in o_{1}$ and $\{c_{4},c_{5},c_{6}\} \in o_{2}$. If we accept that  $c_{1}=c_{4}$ and $c_{2} \neq c_{5}$, then the set  $O$ corresponds to a set of overlapping ontologies according to Definition \ref{def4.1}. Moreover, let us suppose that there exist a set of queries $Q \equiv \{q_1,q_2,q_3 \}$ and an answer function $f(q_i )$, then a modular domain appears when answers to queries are distributed among ontologies. This fact is expressed as follows: $f(q_1 )=c_2$ and $f(q_2 )=c_5$ and $f(q_3 )=c_1=c_4$. 