# Glazes 

Welcome to the official Risk management wiki page for the **Glazes Clothing E-commerce Website** project. This documentation has been 
complied by the project team for Iteration 3 development lifecycle.     

Our team has identified (6) distinct technical, operational and external risks that could impact our development timeline or project quality. Below is our prioritized risk matrix, complete with team ownership assignments and strategic mitigation plans. 

--- 

## 1. Risk Evaluation & Management Matrix 
| Risk ID | Risk Description | Likelihood | Impact | Risk Rating | Risk Owner | Mitigation Plan | 
| **R1** | **Merge Conflicts & File Loss:** Team Members Accidentally overwrite or delete critical website files when merging local changes to the remote branch. | Medium | High | **High** | Jazmyne-Lee | Enforce a strict workflow where team members always run 'git status' and 'git pull origin main' *before* attempting to push any local updates. |
| **R2** | **Scope Creep/ Schedule Delays:**  Spending too much time adjusting advances CSS layout or adding unrequested features, causing the team to miss iteration submission deadline. | High | Medium | **High** | Jazmyne-Lee | Establish strict boundaries for what belongs in the active sprint. Prioritizing completing core pages ('index.html, product frameworks) before customizing aesthetics. |
| **R3** | **Broken Checkout or Form Scripts:** JavaScript bugs or unhandled errors causing the interactive customer booking forms or checkout buttons to fail during  final testing. | Medium | **High** | Jazmyne-Lee | Implementing isolated sandbox environments for all scripting behaviors before pushing them to the main line. Build static fallback layouts. |   
| **R4** | **Team Communication Breakdown:** Misunderstanding regarding page design delegation, leading to fragmented file structures, missing documents assets, or duplicated work. | Medium | Medium |**Medium** | Jazmyne-Lee | Hold mandatory weekly stand-up synchronization meetings and log all active directory changes on our shared agile tracking board immediately. |    
| **R5** | **Relative File Path Inconsistencies:** Faulty relative path in HTML layouts anchor tags or image elements, causing broken navigation links when running on different local systems. | High | Low | **Medium** | Jazmyne-Lee | Standardize project folder paths explicitly from Day 1. Use clean, normalized root-relative directories for all core cascading style assets ('style.css'). | 
| **R6** | **Client Asset Production Delays:** The client delay providing high-resolution product inventory imagery or descriptive marketing copy. | Medium | Medium | **Medium** | Jazmyne-Lee | Utilize realistic placeholder typography (Lorem Ipsum) and structural templates so functional front-end development can proceed smoothly. |   

--- 

## 2. Core Risk Insight & Reflection 
### Primary Area of Concern: Version Control Stability (R1)  
Because multiple team collaborators are frequently pushing code changes from their local machine to a single remote repository, version control safety remains our primary focus. Adhering closely to clean branching rules and standard validation steps ('git status') prevents code regression and ensures project continuity.  

## Project Boundaries & Scope Control (R2) 
With rigorous timeline targets across Iteration3, our project manager will closely monitor features creep. Aesthetic updates will remain secondary to delivering fully responsive, valid semantic structures. 

