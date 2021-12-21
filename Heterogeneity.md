One of the main issue we want to deal with in Onto<em>Smart}</em> is the possibility that the ontology language we are using or decided to use might not be expressive enough (e.g **OWL** for n-ary relations). 

Although, replacing the previously chosen language could be our first strategy, such a change could substantially reduce the performance of our system  because more expressive languages tend to be undecidable.  Therefore, within our Heterogeneity building block a heterogeneous ontological architecture can be integrated in our system. Fig. [Heterogeneous Layering](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/heterogeneous%20layering.png) illustrates how this integration should take place. 


### Heterogeneous Layering
![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/heterogeneous%20layering.png)



Our heterogeneous architecture is divided into two layers: the first one corresponds to the Decidability layer. This layer will contain the corresponding part of our ontology that can be written in a decidable language like \gls{owl}. In contrast, when we define the expressiveness layer of our ontology, ontology components, that are non-expressible in \gls{owl}, are represented using \gls{casl}, or \gls{cl}. For this more expressive representation, we follow the \gls{casl} structure \cite{luttich_specification_2004}, as shown in the layer of Fig.\ref{figure3-3}.  A basic specification is defined to contain the part of our ontology that cannot be represented in \gls{owl}. Within a structure specification (Structure Spec), a Basic Spec and \gls{owl}-\gls{dl} Spec can coexist in an environment which will enable proofs over the heterogeneous knowledge base. The result obtained from such proofs can then be used to validate our instantiated model.
