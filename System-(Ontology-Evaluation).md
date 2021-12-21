In science, quality measurement is mostly related to variables of **accuracy** and **precision**.  In regard to ontology quality measurement, there is no general agreement on what has to be measured, whether an ontology is a product or a given application based on ontology. According to our criteria, the lack of agreement of quality measurement occurs because of the categorization of ontology. That means, some ontologies are not developed to be used directly in applications, limiting their evaluation in an application-centred approach, while others are developed for a given application. Therefore, we divide our evaluation process as follows:



* Evaluation based on the inputs, product and development process.
	This evaluation is itself subdivided into the following stages:
     * Input quality assurance, through the input ontology evaluation procedure.
     * Structured measurement, implementing the metrics recommended by [[28]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#28). These authors are of the opinion that empirical studies are needed to validate how different metrics are capable of judging about quality properties and their interpretation. They consequently developed a tool called Onto-metrics, which considered metrics indicators such as Number of classes (**noc**), Number of Instances (**noi**), Number of Properties (**nop**), Number of Root Classes (**norc**), Number of leaf Classes (**nolc**), Average Population (**ap**), among others.
     * Modularity, as a criterion to classify patterns, is mostly to provide judgments about quality,  considering that implanting wrong patterns will affect the quality of a system as a whole [[29]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#29).
     * Re-usability, as an average metric for re utilization, will indicate how interoperable   the system is by using inherited terms as a reference. For this task we will follow a criterion similar to that proposed by [[30]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#30), with the difference that we considered not pairs, but networks of ontologies. 


* Evaluation related with functionality and implementation.
	
	This evaluation is, in our opinion, the most crucial one, but it is necessarily subject to the actual system development. In other words, this evaluation can only be done when some functional part of the system is able to carry out certain tasks. For a successful evaluation, developers should have previously categorized activities, their complexity level, similar to having a list of competency questions to be answered. The way to define complexity will be:
    * Whether the answer to a query, or to carry out some task, can be done through the ontology, or consultation is required from other ontologies in order to provide the required answer, or carry out the task.
    * If a decidable language is required to execute the corresponding tasks, but the chosen languages are not expressive enough to represent the required knowledge in the knowledge base, such a scenario will oblige us to consider a heterogeneous framework.


With this last step we finish the presentation of Onto<em>Smart</em>, thus in next Section we present a brief comparison with other related methodologies, and in Section (**Section for example use case**) we will present an application use case, where we should make use of resulting ontology or ontology network in order to solve a given task. The possibility of solving of the problem will give us another quality metric. 

Below we present a brief comparison with some other related methodologies. 



