Here, the current task consists of mapping all ontologies against each other so that we can obtain ontological commitments among them.  The resulting mappings per pair of ontologies will be recorded and will be maintained as a hyper-ontological structure over modules, if any (outcome 5). The number of mapping sets grows according to the result of applying Equation 3.1 [[25]](https://github.com/luisenriqueramos1977/OntoSmart/wiki/References#25) to the number of ontologies. Where _n_ corresponds to the number of ontologies to be mapped. For instance, in the case that we have 10 ontologies, we should carry out 45 pairings for analysis:

**Equation 3.1**

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{n!}{(n-2)!2!}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{n!}{(n-2)!2!}" title="\frac{n!}{(n-2)!2!}" /></a>


We can synthesize the result of this mapping among a set of ontologies as depicted in Fig. [Modular Ontology](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/modular_patterns.png). There, we show three possible outputs of this task. \textbf{Model 1}, corresponds to a main ontology or subsumer (big blue oval) combined with a larger set of smaller ontologies (small blue ovals). Such an ontological pattern  includes a unique subsumer ontology, with a set of  terms that can be used as a connector with the terms of another subsumable ontology.  This model could be related to the \gls{ulo} approach, however we must confirm such ontology is accepted as \gls{ulo}. In this case, such a pattern differs from the definition of \textit{upper ontology} in the sense that the resulting upper ontology of \textbf{Model 1} is \textit{upper} to the given network of ontology, consequently the upper ontology of \textbf{Model 1} is not necessarily a generalization. We will refer to this pattern as an ontological specialization   into the target domain -- in other words an ontological specialization occurs when, in a network of ontologies, there are two or more ontologies linked by means of an upper ontology of the same network.  

\begin{figure}
	\centering
	\begin{minipage}{.5\textwidth}
		\includegraphics[scale=0.25]{figure-chapterIII/figure3-2}\\
		\caption{Modular Patterns}
		\label{figure3-2}
	\end{minipage}%
	\begin{minipage}{.5\textwidth}
		\centering
		\includegraphics[scale=0.25]{figure-chapterIII/figure3-3.pdf}
		\caption{Heterogeneous Layering}
		\label{figure3-3}
	\end{minipage}
\end{figure}



In general, subsumable ontologies should be imported into the subsumption structure, and then we can proceed with the activity of Axiomatization Requirements Evaluation.  However, before doing this, it is necessary to consider the size of the resulting ontology and its consistency. 

Meanwhile, \textbf{Model 2} appears when, from the group of ontologies under analysis, most of the mappings in the network of ontologies are distributed among ontologies, and is not evident, as in \textbf{Model 1}, the interdependence with a main ontology. This will be used as an indicator of the commonality in the criteria for representing a given domain by the ontological engineers who proposed every individual ontology of the network.

The resulting ontology should have a size that keeps it manageable, and should not create inconsistencies when integrated with other subsumable ontologies. Otherwise, we can proceed to extract the common existing ontology modules in our model, generating \textbf{Model 3}. In \textbf{Model 3}, we highlighted the presence of new modules and we also reduced the symbolic size of the main ontology, considering that the numbers of concepts in it are reduced, and now they are part of the extracted module. This last action should reduce the number of inconsistencies and facilitate the management of \textbf{Model 1} by its modification towards \textbf{Model 3}.


At this point we should have one of the following options available: 


\begin{enumerate}
	\item One ontology, if we have developed one from scratch, 
	\item One ontology developed from a group of ontologies, 
	\item A set of linked (or to be linked) ontologies for reuse, or
	\item a group of ontology modules.  
\end{enumerate}


In the next Building Block description, we will describe the Modularity Building block, and present a proposal work flow.







![](https://github.com/luisenriqueramos1977/OntoSmart/blob/main/images/modular_patterns.png)