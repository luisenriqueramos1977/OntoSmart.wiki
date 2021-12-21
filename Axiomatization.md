\subsubsection{Axiomatization}\label{axiomatization}


From the intended use of an ontology, it is possible to draft the axiomatization requirements for our ontology or ontologies. Ontologies can be categorized among the so called lightweight and heavyweight ontologies.  Both kinds of ontologies can coexist in one application or framework, but both will be differentiated based on their use. On the one hand, lightweight ontologies are basically controlled vocabularies. This kind of ontology mainly contains subsumption axioms, that means axiomatization of concepts consists in defining concepts as sub-classes of other concepts only. Concepts only with subsumption axioms are called \textbf{primitive concepts}. On the other hand, heavyweight ontologies contain concepts with additional formal axioms and restrictions, when concepts contain these additional axioms, they are called \textbf{defined concepts}. Thus, in one ontology we could fine primitive and define concepts, being necessary a metric to define when an ontology is light weighted or heavy weighted. 
Although, the difference between them is clear, we propose Equation \ref{eq.3.2} as the metric criterion to judge when an ontology can be considered as heavyweight or lightweight, where $ac$ corresponds to the percentage of defined concepts in ontology, $dc$ corresponds to the quantity of defined or restricted concepts in ontology, and finally $tc$ corresponds to the total numbers of concepts presented in ontology.

\begin{equation}\label{eq.3.2}
	ac= (\frac{dc}{tc})*100
\end{equation}

Where:
\begin{itemize}
	\item $dc$: is the number of defined or restricted concepts in ontology,
	\item $tc$: is the total numbers of concepts presented in ontology, and
	\item $ac$: then gives the average of defined concepts in ontology.
\end{itemize}

But, before making such an estimation, we need to define if we require either a lightweight or a heavyweight ontology. Our criterion is: if the ontology is only for consultation of terms, or only for checking properties, then we have a lightweight task, and a lightweight ontology can be used. If, additionally, we require to perform precise classifications and to create or to select restricted sets of concepts or individuals, then we are in the presence of a heavyweight task. Consequently, we require a heavyweight ontology. The presence of defined concepts in the ontologies in reuse is also another indicator of the need for heavyweight ontologies.

The existence of heavyweight ontologies indicates that the axiomatization process should be carefully considered in order to determine if the target language constructors are expressive enough to reach the expressiveness level required to fulfill our requirements. We have to be aware of the following indicators:
\begin{itemize}
	\item The presence of n-ary relations (higher than binary).
	\item Mereotopological Relations.
	\item Procedural reasoning and different unit systems
\end{itemize}

The aforementioned requirements could possibly enhance the expressiveness level of any language using them in a higher level. If any of them are present in the ontology or ontologies, limiting the full implementation of our model, then we should proceed   with a heterogeneity analysis to determine if a heterogeneous layer is required (outcome 6). Otherwise, we can proceed with system implementation.