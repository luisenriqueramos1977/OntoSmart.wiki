


---
header-includes:
  - \usepackage[ruled,vlined,linesnumbered]{algorithm2e}
---
# Algorithm 1
Just a sample algorithmn
\begin{algorithm}[H]
\DontPrintSemicolon
\SetAlgoLined
\KwResult{Write here the result}
\SetKwInOut{Input}{Input}\SetKwInOut{Output}{Output}
\Input{Write here the input}
\Output{Write here the output}
\BlankLine
\While{While condition}{
    instructions\;
    \eIf{condition}{
        instructions1\;
        instructions2\;
    }{
        instructions3\;
    }
}
\caption{While loop with If/Else condition}
\end{algorithm} 
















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
Procedure{Preprocessing}{$O_{1},O_{2}$}\Comment{Preprocessing Repository} 
		\ForAll{$O_{1}\not=O_{2}$} 
		\State MATCHING\{$O_{1},O_{2}$\}
		\EndFor
		\EndProcedure \Comment{End of preprocessing}
		
		\Procedure{Matching}{$a,b$}\Comment{Matching every pair of ontologies in repository} 
		
		\State mapping $=$ Yam++\{$O_{1},O_{2}$\}
		\State $C_{1}=ExtractConceptFrom\{O_{1}\}$
		\State $C_{2}=ExtractConceptFrom\{O_{2}\}$ 
		\State $mt=matching\{C_{1},C_{2}\}$ \Comment{Evaluates if matching is true} 
		\If{$mt$}
		\State $CreateHyperMatchingRecord H_{r}$
		\State $StoreinHyperMatchingRecord \{C_{1},C_{2},H_{r}\}$
		\EndIf
		\EndProcedure \Comment{End of Matching}
		
		\Procedure{CleanHyperMatchingRecord}{$H_{r}$} 
		\For{$r \gets 0$ to $n$} 
		\State $ExpertValidate\{H_{r}\}$
		\If{$ExpertValidate\{H_{r}\} = FALSE$}
		\State $DeleteHyperMatchingRecord$ $H_{r}$
		\Else
		\State $r=r+1$
		\State $Continue$      
		\EndIf
		\EndFor
		\EndProcedure \Comment{End of CleanHyperMatchingRecord}
		\State $Hypersubsummed = GetSubsummedwithHypermapping\{C_{1},C_{2}\}$
```	


### algorithm2
	\caption{Pseudo Code for Compute Hyper Module}\label{algorithm2} 
		
		\Procedure{ComputeHyperModule}{$H_{r}$}
		
		\For{$r \gets 0$ to $n$}
		\State $GetMatchingConcept\{C_{1},C_{2}\}$
		\State $Hypersubsummed = GetSubsummedwithHyperMapping\{C_{1},C_{2}\}$
		\State $Hypersubsummer = GetSubsummerwithHyperMapping\{C_{1},C_{2}\}$
		\If{$Hypersubsummed$ \textbf{AND} $Hypersubsummer = 0$}
		\State $MonoModuleRecord\{C_{1},C_{2},H_{r}\}$
		\Else
		\State $StoreMultiModuleRecord\{C_{1},C_{2},H_{r}\}$
		\EndIf
		\EndFor
		
		\Comment{End of for getting mono-module and multi-modules}
		
		\For{$r \gets 0$ to $n$}
		$GetMultimuduleRecord\{C_{n}\}$
		\If{$C_{n}$ $SubsummesSomeC = \textbf{TRUE} $ \textbf{AND}  $C_{n}$ $SubsummedbySomeC = \textbf{FALSE} $}
		
		\State $UpperBound\{C_{n},H_{r}\}$
		
		\Else
		
		\If{$C_{n}$ $SubsummesSomeC = \textbf{FALSE} $ \textbf{AND}  $C_{n}$ $SubsummedbySomeC = \textbf{TRUE} $}
		
		\State  $LowerBound\{C_{n},H_{r}\}$
		
		\EndIf
		\EndIf
		\State $SetHyperModule\{UpperBound C_{n},LowerBound C_{n}$, $MultimoduleRecord,H_{r}\}$
		\EndFor
		\EndProcedure
		


With regards to the previous described Algorithms, in the related literature we found a similar algorithm proposed by \cite{oliver_kutz_chinese_2010} to generate hyper modules from a multi-ontology environment. Comparatively Algorithms \ref{algorithm1} and \ref{algorithm2}, presented here as part of our proposal for this part of the whole methodology, differ from their work in that we include:

\begin{itemize}
	\item A validation procedure by an expert
	\item Generation of two types of hyper modules, and that the creation of such modules is based on a closure procedure that includes the identification of root and leaf nodes or concepts. 
	\item Some metrics of hyper module quality are included to provide the Ontological Engineer with tools to evaluate the resulting modules. 
	
\end{itemize}, 


Additionally, we provide a quality metric mechanism for hyper modules applying the following metrics and criteria:



\begin{equation}\label{eq.4.7}
	MQ=\frac{\sum_{j=1}^{P_{i,j}} N_{C_{h} \in C_{m}}  } {\sum_{k=1}^{P_{i,j}} N_{C_{ \in C_{m}}}}
\end{equation}


Where $MQ$ sizes the quality of the module under evaluation, $P_{i,j}$  corresponds to a given subsumption arc where a hyper mapped   concept of a hyper module is present; furthermore    $N_{C\in C_{m}}$corresponds to the number of all concepts that are subsumed by $C_{m}$, and $N_{Ch \in C_{m}}$ corresponds to the number of those concepts that are equally subsumed by $C_{m}$, but have hyper mappings to some other ontology. The formula returns a value between 0 and 1, indicating from the many concepts in a given module generated among a pair of ontologies,what proportion is related to any other arbitrary ontology. In this case the higher the value, more related the module to third ontologies, the better the quality. An hyper module with $MQ = 0$ indicates this module must be evaluated as  \texttt{mono\_module} instead of \texttt{multi\_module}.

We also want to measure the distribution level of a concept $C_{n}$ in a Section of the hyper mapped network and the same concept $C_{hs}$ in the total network. The greater presence of the given concept in both cases, the better it is. For this metric we define the following sets:

\begin{itemize}
	\item 	For each ontology $O_{h}$, the set of nodes $C_{hs} \in O_{h}$ which are subsumed by a mapped concept.
	
	\item 	$N_{O_{d}}$  corresponds to the number of all  ontologies $O_{d}$ of the domain under study.
	
	\item 	$N_{O_{b}}$  corresponds to the number of   ontologies of the domain under study which have a mapped concept. $ O_{b} \leq \ O_{d} $.
	
\end{itemize}



The sets defined above let us create two regions in the network of ontologies. One inner most formed by the concepts of a given hyper-module, and one outermost formed by the concepts that are not directly mapped in the hyper-module, but that belong to the other ontologies in the domain. Fig. \ref{figure4-42} illustrates this scenario. 

In this case we are interested to know how many times a concept appears in the hyper module, and to how many concepts out of the hyper module is linked. In the more ontologies the concept is present, the strengthen the concept will be. That means there is more possibilities to use this concept for interoperability. We name to this relation \textit{Strength}. This strength comes from the possibility to provide interoperability is these regions. There is one strength related to the hyper module itself, which we call it \gls{bs}, and there is another related to the network of ontologies, which we call it \gls{ds}. After defining the sets, and describe the intuitions we can then formalized these metrics as follows:

\begin{itemize}
	\item Bounded Strength:
	\begin{equation}\label{BoundedStrength}
		BS = \dfrac{N_{C_{hs}\in O_{h}}}{N_{O_{d}}}
	\end{equation}
	
	Where $N_{C_{hs}\in O_{h}}$  corresponds to the number of times that a concept of a hyper module appears in the network of ontologies and  ${N_{O_{d}}}$ was defined above.  
	
	
	\item Domain Strength
	
	\begin{equation}\label{DomainStrength}
		DS = \dfrac{N_{C_{hs}\in O_{h}}}{N_{O_{b}}}
	\end{equation}
	
	
	Where $N_{C_{hs}\in O_{h}}$ and ${N_{O_{b}}}$ were explained for the previous metric. 
	
\end{itemize}


\begin{figure}
	\centering
	\begin{minipage}{.5\textwidth}
		\includegraphics[scale=0.25]{figure-chapterIV/fig4-42}\\
		\caption{Domain and Boundary Illustration}
		\label{figure4-42}
	\end{minipage}%
	\begin{minipage}{.5\textwidth}
		\centering
		\includegraphics[scale=0.25]{figure-chapterIV/fig4-12}\\
		\caption{Average $C_{x}$ Deployment}
		\label{figure4-12}
	\end{minipage}
\end{figure}


Thus, the following measurement function M was implemented:

\begin{equation}
	M=〈D,S,mp〉
\end{equation}

\

\noindent 
Where:

$\langle D \rangle =Dimension$ is the graph property   we want  to measure, e.g depth, breath or deployment. 

$ \langle S_{x} \rangle $ $=$ $Set$ $ of $ $ graph$ $ element$s is the collection of elements  in the $x$ graph, those elements correspond to nodes or arcs. In ontology, these elements can define instances or “is a” arcs.  $x$ corresponds to the type of graph   or ontology we are considering, these can be source, upper or target ontology. 

$ \langle mp \rangle $ $=$ $Measurement$ $ procedure$ is the procedure followed to perform the measurement of the given dimension. 


When applying a measurement procedure $mp$ to obtain a value of the dimension $D$ over a set $S$ of graph elements, we obtain  the  value of M:

\begin{equation}
	mp_{D,S}   \longrightarrow  m   \in R 
\end{equation}


In contrast to the approach of \cite{gangemi_modelling_2006}, which was proposed for the evaluation of individual ontologies, we define several measurement sets. That is a multi-ontology environment from where several modules can be obtained. Those sets were: 


\begin{itemize}
	\item 	The set of upper nodes $C_{u} \in  O_{u}$, where upper nodes are those concepts of the upper ontology that are  mapped to $C_{s} \in  O_{s} $ in the source ontology and  $C_{t} \in O_{t} $, in the target ontology.
	
	\item 	The set of source nodes $C_{s} \in  O_{s}$, where source nodes correspond to those which are  mapped to a set of upper nodes in $O_{u}$. 
	
	\item 	The set of target nodes $C_{t}  \in  O_{t} $, where target nodes correspond to those which have positive mappings  to a set of upper nodes of $O_{u}$. 
	
	\item 	The set of deployed nodes $DEPC_{j \in O{x}}$, connected to the same positive mapped node (concepts) $C_{j}$ in an ontology $O{x}$, which can be source or target ontology.
	
	\item 	The set of mappings $MP$ where $MP$ groups sequences of directly mapped concepts from independent ontologies starting in the source concept  $C_{u} \in O_{u} $ and ending in a target concept $C_{t} \in O_{t}$. 
	
	\item 	The set of deployment levels (depth) $LD$, where a deployment level is measured from a mapped  concept, either source or target or to the leaf concept. That is, the number of branches that start in the mapped concept and end in the leaf concept. In Fig. \ref{figure4-12} we measure deployment level in $C_{t}$ and  $C_{s}$,  nor in $C_{u}$. 
	
\end{itemize}

With the definition of the terminology depicted above, we can proceed to propose the following metrics in order to determine when an ontology is upper level. 

\begin{enumerate}
	\item Deployment Measures:
	This metric is illustrated in Fig. \ref{figure4-12}. It indicates how new concepts derive from a mapped concept   which serves as root, either source or target. This measurement provides a numeric relation between the number of mappings present in the ontology, and the number of concepts that are derived from the mapped concept which serves as root. This indicates how many newer concepts arise among mappings, giving us an idea of growth within the mapping instances. 
	
	The following were the specific deployment measurements used in our evaluation:
	
	\begin{itemize}
		
		
		\item[a] Average $C_{x}$ Deployment:
		
		
		\begin{equation}\label{AverageDeployment}
			ADC_{x} = \frac{1}{N_{MP(C_{x})}} \sum_{j=1}^{N_{MP(C_{x})}} DEPC_{j} \in O_{x}
		\end{equation}
		
		Where $O_{x}$ corresponds to an ontology, of kind $x$ either source or target, $C_{x}$ refers to a given concept in one of those graphs or ontologies, and ${N_{MP(C_{x})}}$ represents the numbers of mappings from source to target ontologies. In  Fig. \ref{figure4-12} we provide an example of this metric, there are ontologies ($O_{x_{1}}$ and $O_{x_{2}}$)  mapped to an Upper ontology $O_{u}$. The mapping obtains one concept in each ontology, both ontologies are identified with an “$x$” subscript because ontology can be a source or a target. There are also 2 sets of deployed nodes, those are $DEPC_{1}$ and $DEPC_{2}$.
		
		Besides obtaining a relation between deployed nodes and mapping, we also considered it necessary to measure the average of concept mappings per ontology $MP(O_{x})$ in source or target ontology. For this we introduce the following metric:
		
		
		\item[b] \gls{ast}:
		
		\begin{equation}\label{eq.4.6}
			AST =  \frac{N_{MP(O_{x})}}{N_{O_{s,t}}}
		\end{equation}
		
		Where \texttt{\gls{ast}} provides the average of mappings distributed among source and target ontology for a given upper ontology. 
		
	\end{itemize}
	
	
\end{enumerate}



Within this specific procedure we continue with our methodology proposed in Fig. \ref{figure3-1}, specifically in the \texttt{Hyper-Rel} and \texttt{Modularity} activities. 


In the next Building Block description, we will discuss the Axiomatization requirements. 
