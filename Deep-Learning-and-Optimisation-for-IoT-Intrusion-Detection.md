Welcome to the Cybersecurity-and-IoT-Analysis wiki!

# IoT Intrusion Detection System Using Deep Learning and Enhanced Transient Search Optimization

## Critical Research Analysis

Describe the pipeline: what does CNN do (feature extraction), what does TSODE do 
(feature selection), and where is the classifier trained? 
This paper proposes a CNN–TSODE-based intrusion detection system for IoT environments, which uses a two-stage 
pipeline integrating deep learning with metaheuristic feature selection. In the first stage, the model uses a 
Convolutional Neural Network (CNN) to extract features rather than perform final classification, processing pre
processed network traffic through convolutional, pooling, and fully connected layers to learn hierarchical 
representations of attack patterns. The model derives a compact feature vector from the third fully connected 
layer (FC3), capturing high-level patterns in the data. 
Overall, this modular pipeline aims to reduce feature dimensionality while increasing detection accuracy, though 
integrating several components adds computational complexity. 
Enhanced Transient Search Optimisation (TSODE) is used in the second stage to choose features. TSODE uses a 
fitness function that combines feature reduction and classification error to evaluate feature subsets represented as 
binary vectors. During the optimisation phase, the model uses a K-Nearest Neighbour (KNN) classifier to evaluate 
the performance of each feature subset. Consequently, during feature selection, KNN classifies, while CNN learns 
informative features. 

## Critical Evaluation of Dataset Selection and IoT Realism


The evaluation uses four datasets: KDDCup-99, NSL-KDD, BoT-IoT, and CICIDS-2017. Raising questions about the 
realism of IoT, even if it offers cross-dataset validation. The NSL-KDD and KDDCup-99 datasets are outdated and do 
not accurately represent contemporary IoT environments. Important features like varied protocols, limited 
devices, and dynamic network behaviour are absent. Strong performance on these datasets therefore shows 
efficacy on conventional intrusion detection benchmarks rather than practical IoT applications. 
NSL-KDD inherits outdated concepts even though it lessens the redundancy found in KDDCup-99. The BoT-IoT 
dataset, on the other hand, is more relevant since it contains data from IoT devices such as smart home systems;; 
however, this is just one aspect of the evaluation. The focus is further diverted from IoT-specific situations by the 
addition of CICIDS-2017, which represents enterprise traffic. 
 Therefore, while the experimental setup shows broad resilience, claims of IoT-specific efficacy are weakened. The 
results demonstrate benchmark performance rather than proving the real-world viability of IoT implementation. 
 
## TSODE Exploration and Exploitation Balance in IDS Feature Selection

 
The article makes the case that by adding Differential Evolution (DE) mechanisms to the Transient Search 
Optimisation algorithm, TSODE enhances the ratio of exploration to exploitation. Due to the high-dimensional and 
combinatorial nature of the search space, this balance is crucial for feature selection. While exploitation focuses 
on refining promising solutions, exploration enables the algorithm to examine a range of feature subsets.  
The algorithm may select a suboptimal feature subset when exploitation predominates, leading it to prematurely 
converge to a local optimum. Because redundant or irrelevant features may be retained, this could result in 
reduced accuracy or more false positives in intrusion detection. On the other hand, too much exploration might 
decrease efficiency and hinder convergence. 
To improve search capabilities and increase population diversity, TSODE applies DE-based mutation and crossover 
operations. Consequently, the algorithm can escape local optima and continue searching for superior feature 
combinations. This improves classification performance while reducing model complexity in the IDS by increasing 
the likelihood of selecting a compact, discriminative feature subset. 
 
Second Paper Name: Machine Learning for Authentication and Authorization in IoT: Taxonomy, 
Challenges, Future Directions 
 
## Machine Learning-Based Authentication and Authorisation Taxonomy

### Data Sources and Feature Selection
 
Category: Techniques for AA (Specifically, Machine Learning-Based Authentication Schemes). 
Relied-Upon Data/Features: this category heavily relies on devices and network level data 
specifically extracted from physical layer of IOT structure. Because traditional security techniques 
are difficult to scale for resource constrained IOT devices. 
Spatial correlation of wireless channel characteristics: this includes extracting exact devices 
and network features such as Received Signal Strength, Channel State Information (RSSI), Channel 
Impulse Responses (CIR), and Media Access Control (MAC) addresses. 
Temporal and Behavioural data: it also relies on time based behavioural features such as duration 
between packets or time of arrival of packet. 
Why they matter: These features essentially act as a unique device “fingerprint” providing a 
lightweight security mechanism without heavy computational overhead. 
Why ML is needed: Wireless channels are highly dynamic, meaning these spatial and temporal 
parameters fluctuate constantly and are incredibly hard to track using traditional static rules so 
Machine learning is required because it can continuously learn, adapt and validate the 
everchanging physical layer identity of the wireless nodes. 
  
 
 
 
 
## Authentication and Authorisation Threat Scenario
 
Threat Scenario: Spoofing Attacks: In a Spoofing attack, an impostor or malicious node attempts 
to claim identity of legitimate IOT device to gain unauthorised access. 
  
How ML Helps: because wireless channels are dynamic it is difficult to set a static role to detect 
spoofers while machine learning helps by continuously learning and validating the ever-changing 
physical layer identities of wireless notes for example: 
Unsupervised learning models (like the infinite Gaussian mixture model) can analyse RSSI and 
packets timing to identify Spoofers in vicinity. 
Deep neural networks (DNN) can extract CSI features from a requesters signal to detect spoofing 
attacks with over 94.5% accuracy. 
  
How ML Introduces a New Attack Surface: integrated machine learning directly introduces the 
threat of adverse machine learning attackers can target the machine learning algorithms 
themselves by: 
Poisoning Attacks: an attack can deliberately inject malicious or fake data into a machine learning 
training dataset. 
  
Adversarial Inputs & Model Manipulation: Adversaries can use reverse engineering to craft 
adversarial inputs. By making slight deliberate modifications such as adding a minimal quantity of 
noise to a Physical layer signal attackers can trick the ML algorithm into making unpredictable 
errors or bypassing detection entirely (malware skipping attacks) 
  
Learning Impairment: These malicious injections severely impaired the learning process causing 
the system to learn a weak or flawed paradigm which attackers can lead exploited to bypass 
detection such as malware skipping attacks. 
 
 
 
## Evaluating Authentication and Authorisation Resilience

### False Acceptance Rate (FAR) and False Rejection Rate (FRR)

 Propose one evaluation criterion for “AA resiliency” that goes beyond accuracy 
(e.g., robustness, latency, false acceptance risk). 
Evaluation Criterion: The trade-off between False Acceptance Rate (FAR) and False Rejection Rate 
(FRR). 
Explanation for "AA Resiliency": While accuracy measures general correctness, true resiliency in 
an authorization system hinges on balancing FAR and FRR through careful threshold selection. 
• FAR measures the rate at which the system incorrectly recognizes and accepts an attacker 
based on its classification threshold. 
• FRR measures how often legitimate devices are wrongly denied access because an overly 
high or strict classification criterion is used. 
Evaluating AA resiliency requires looking at this direct trade-off. If a system sets its threshold too 
high to perfectly minimize FAR, it risks locking out valid nodes, destroying network availability. A 
truly resilient ML scheme must identify the optimal threshold often evaluated using the Equal Error 
Rate (EER) where FAR and FRR overlap to maintain high security against intruders without 
sacrificing usability for legitimate devices 
 
 
# Frequency Analysis and Character Substitution in Python

## Letter Frequency Analysis
 
 
<img width="362" height="668" alt="image" src="https://github.com/user-attachments/assets/6e03df8d-7ca8-46d7-86c6-e4d56c5073ed" />

 
 
 
# Character Substitution and Text Processing in Python
 
 
<img width="694" height="112" alt="image" src="https://github.com/user-attachments/assets/b5ed86c7-e860-44df-8d67-152bd94738a5" />

 
 
 
 
# IoT Network Traffic Analysis and Anomaly Detection

## Device Metrics and Rule-Based Classification

<img width="676" height="100" alt="IoT Device Metrics" src="https://github.com/user-attachments/assets/25178bf9-fa48-491d-80da-e4e96cd57673" />
