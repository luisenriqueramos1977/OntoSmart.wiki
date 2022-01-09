As it can be evidenced in the figure (below), Onto<em>Smart</em> is divided in two large Sections, identified as **Development** and **Implementation**. That is because we developed Onto<em>Smart</em> in an application-centered context, given that we consider that using methodologies' products in applications is the best way to evaluate the methodology itself.



Thus, going into a first abstraction level across Onto<em>Smart</em> Building Blocks: 
* **Initial Activities** are those where the Ontology Engineer or working team roughly defines the target domain to be modeled, meaning that the domain shall be outlined and general objectives and purpose(s) listed. 
* **Domain Specification** activities are then a continuation of the previous activity. In this stage, the Ontology Engineer or working team has to focus on detailed, measurable sub-objectives and specific goals.  In other words, objectives should include measurable elements which will permit us to measure our success level. Candidate sources of knowledge have to be proposed at this stage as well.  The type and amount of documentary sources, their size and formats have all to be listed; this information is used later to define development and implementation software tools.  In most ontology development methodologies, this stage commonly relies on the definition of CQ for which the developed or chosen ontology has to provide answers. Competency tasks that will likely require ontology (reasoning) can also be included. 
* [Reusability](https://github.com/luisenriqueramos1977/OntoSmart/wiki/Reusability), because we also considered it worthwhile to include reuse activities as an indicator to measure the re-utilization level of previous existing ontologies. In Subsection **reusability_task** we described more details of this building block, regarding the quality evaluation of candidate input ontologies, and we also provide a group of candidates output scenarios. **Reusability** has two branches, one toward implementation, and another toward **Multiontology**.

* **Multiontology**, at this stage a full reusable ontology is not available, and then we have to evaluate a multiontology (individual) scenario. If this is the case, we can pass it to implementation. On the contrary, then we have to go to the next Building Block, that is **HyperRelations**.

* **HyperRelations**, can be found by applying standard matching and alignment technologies, if such mappings are not found we can pass to implementation, if not the case we can pass to **Modularity** Building Block.

* **Modularity**, results from the verification of previous ontologies from which hyper-relations and also individual ontological modules can be extracted, if any. In Subsection **hyper_mod_ext** we present a detailed description of this building block, and the respective algorithms recommended for modularization. 

* **axiomatization**, in this Building Block the reasoning requirements are reviewed in detail, and compared with the current implementation language logic. From this block, we decide whether or not we can pass to implementation, or if by the contrary we must proceed to **Heterogeneity**. 

* **Heterogeneity**, we proceed to evaluate the reasoning requirements, and to draw the bridge among the respective logics to reach the scheduled goals. From **Axiomatization** or  **Heterogeneity**, we proceed to implementation. 

* **Implementation** in most Ontology Engineering is a common activity in most Ontology Methodologies. It implies the implementation of the ontology in a target ontology language. Of course, given that our methodology is reusability-focused, at this stage is highly likely to have an ontology or group of ontologies implemented in a given ontology language. If not the case, then we must proceed to implement it. At the end of our methodology, we present the **System Evaluation** Building Block. 

* **System Evaluation** Our evaluation recommendation is twofold, first considering the development process, and also considering functionality and application, Subsection **system_evaluation** we described more details of our approach.

* **Return_Disp** is a stage used in the case the previous step was not satisfactory, then we return to the initial stage and repeat the procedure.

### OntoSmart Building Blocks

[[https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/ontosmart_12_2021_building_blocks.png]]


Every Building Blocks redirect to a Section, where they are described in detail, and in most cases, we provide additional elements like definitions and metrics which will help us along with the use of Onto<em>Smart</em>. We also included some Sections with experimental implementations of Onto<em>Smart</em>, and **Onto<em>Smart</em>  Suit** a Software Application where Onto<em>Smart</em>  is being progressive implemented. 


