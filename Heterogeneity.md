One of the main issues we want to deal with in Onto<em>Smart}</em> is the possibility that the ontology language we are using or decided to use might not be expressive enough (e.g **OWL** for n-ary relations). 

Although, replacing the previously chosen language could be our first strategy, such a change could substantially reduce the performance of our system because more expressive languages tend to be undecidable.  Therefore, within our Heterogeneity building block a heterogeneous ontological architecture can be integrated into our system. Fig. [Heterogeneous Layering](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/heterogeneous%20layering.png) illustrates how this integration should take place. 


### Heterogeneous Layering
![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/heterogeneous%20layering.png)



Our heterogeneous architecture is divided into two layers: the first one corresponds to the Decidability layer. This layer will contain the corresponding part of our ontology that can be written in a decidable language like **owl**. In contrast, when we define the expressiveness layer of our ontology, ontology components, that are non-expressible in **owl**, are represented using **casl**, or **cl**. For this more expressive representation, we follow the **casl** structure [[43]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#43), as shown in the layer of Fig.[Heterogeneous Layering](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/heterogeneous%20layering.png).  A basic specification is defined to contain the part of our ontology that cannot be represented in **owl**. Within a structure specification (Structure Spec), a Basic Spec and **owl**-**dl** Spec can coexist in an environment which will enable proofs over the heterogeneous knowledge base. The result obtained from such proofs can then be used to validate our instantiated model.
