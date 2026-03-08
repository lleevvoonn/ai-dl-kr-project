\# AI Project: Deep Learning and Knowledge Representation



\## Author

Levon Budaghyan



\## Project Overview



This repository contains two Artificial Intelligence projects:



1\. \*\*Facial Recognition System\*\*

&nbsp;  - Uses Deep Learning and the InsightFace framework.

&nbsp;  - Detects faces and generates embeddings using the ArcFace model.

&nbsp;  - Performs identity recognition using similarity comparison.



2\. \*\*Supply Chain Resilience Knowledge Base\*\*

&nbsp;  - Uses an ontology created in Protégé.

&nbsp;  - Models suppliers, parts, and factories.

&nbsp;  - Performs reasoning to detect disruption propagation in the supply chain.



---



\## Repository Structure



AI\_Project

│

├── README.md  

├── requirements.txt  

│

├── src  

│   ├── face\_recognition  

│   │       Face\_Recognition\_Project.ipynb  

│   │

│   └── supply\_chain  

│           ProtegeIntegration.ipynb  

│

├── kb  

│       Supply\_Chain\_Resilience.owl  



---



\## Setup



Install dependencies:



pip install -r requirements.txt



---



\## Running the Project



\### Facial Recognition



Open and run:



src/face\_recognition/Face\_Recognition\_Project.ipynb



\### Supply Chain Knowledge Base



Open and run:



src/supply\_chain/ProtegeIntegration.ipynb



---



\## Knowledge Base



The ontology file used for reasoning is located in:



kb/Supply\_Chain\_Resilience.owl



This ontology models relationships between suppliers, parts, and factories in a supply chain network.



---



\## Results



The facial recognition system evaluates performance using:



\- Top-1 Accuracy

\- Top-3 Accuracy

\- Confusion Matrix



The supply chain reasoning system performs disruption propagation analysis to identify at-risk factories.

