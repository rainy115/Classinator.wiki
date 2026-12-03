## Takeaways From UX Design
## Software Design & Implementation
### Storyboards:

User Story 2.1 Storyboard

<img width="800" height="600" alt="2.1 Storyboard" src="https://github.com/user-attachments/assets/aa2d5806-b18f-4968-aee7-d32a8864607a" />

User Story 2.2 Storyboard
<img width="800" height="600" alt="2.2 Storyboard" src="https://github.com/user-attachments/assets/99c38c84-74d6-48ce-a139-88352ce9d5a6" />

Or 

<img width="800" height="600" alt="2.2 Storyboard" src="https://github.com/user-attachments/assets/63dcf2ab-8cc8-444a-887c-a43e2b46d6b9" />

User Story 2.3 Storyboard
<img width="800" height="600" alt="2.3 Storyboard" src="https://github.com/user-attachments/assets/cb7da1af-16bd-4a0f-bcac-678b67ca33fe" />


User Story 2.4 Storyboard
<img width="800" height="600" alt="2.4 Storyboard" src="https://github.com/user-attachments/assets/2d217e60-f2d2-4a22-9608-36d89aa76cf4" />


User Story 2.5 Storyboard
<img width="800" height="600" alt="2.5 Storyboard" src="https://github.com/user-attachments/assets/fa9c259f-c0d1-4235-8d85-73639d04a49f" />



## What is Next?
1. Replace the remaining hard-coded sample data with database data, and make every saved item (assignments, events, priority) appear everywhere it should.
2. Finish the gaps found in our usability evaluation: delete, clear error messages on the event form, and a consistent theme across all views.
3. Add user accounts, so each student sees only their own assignments, and move the AI key and database settings into documented environment configuration.
4. Add automated tests for the services (priority scoring, validation) and a sample environment file so a new teammate can run the app from a fresh clone.


## [Change Log](https://github.com/rainy115/Classinator/wiki/Change-Log)
Document the changes if any to your requirements, architecture, and/or design. Briefly discuss when those changes were identified and how your team accommodated those changes. 

### Feature 2 Use Case Diagram:
<img width="800" alt="Use Case Diagram" src="https://github.com/user-attachments/assets/80fe21e2-05da-46e8-998c-4c460f805c06" />



## Contributions and Design Decisions
Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece. 

### Anoushka Chavan -- Priority Sidebar + Output (100%):
* Priority handler/output display
* Priority List saved to the database
* scoring function to calculate priority
* ranked list from the scoring function

### Allison Tran -- UI (100%):
* Ask Claudia indicator
* Popup overlay
* 3 preset questions
* Loading/Error states

### Shiv Kumar -- 

### Neil Raji John -- 

### Ricky Paul -- Claudia API Routing + Prompting/Context (100%)
* Set up Gemini API client
* Connected the Claudia UI to the Gemini API
* Provided the model with context on assignments and events
* Wrote the model system prompt to function for our use case


### Anoushka Chavan
- Conceptual Class Diagram:

<img width="800" alt="Conceptual class diagram" src="https://github.com/user-attachments/assets/cce48b49-a8e9-4868-802b-fc53f3189446" />


- Detailed Class Diagram:
<img width="800"  alt="Detailed Class Diagram" src="https://github.com/user-attachments/assets/e42971fa-e6b4-4938-b4fc-9ac7b584598e" />


- Sequence Diagram:
<img width="800" alt="Sequence Diagram 1" src="https://github.com/user-attachments/assets/0f32dcaa-0834-4dae-a20e-2332007d4542" />


- Sequence Diagram:
<img width="800" alt="Sequence Diagram 2" src="https://github.com/user-attachments/assets/c0ca5b28-445d-4ab0-bfe7-0efbe7ca4eed" />

### Allison Tran
- Conceptual Class Diagram
<img width="800" alt="Deliverable 05_ Conceptual Diagram" src="https://github.com/user-attachments/assets/7c862600-e5f1-45e1-9992-f7658665f43d" />

- Detailed Class Diagram:
<img width="800" alt="detailed-class2" src="https://github.com/user-attachments/assets/1a8102bd-bbc5-4e8a-90a1-1858b97ad030" />

- Sequence Diagram:
<img width="800" alt="sequence3" src="https://github.com/user-attachments/assets/78e597d8-ab2c-407f-aff1-6e8042dddb7d" />

- Sequence Diagram:
<img width="800" alt="sequence4" src="https://github.com/user-attachments/assets/d3f2abfc-95ce-467c-843f-fe08a344736d" />


### Shiv Kumar
- Conceptual Class Diagram:
- Detailed Class Diagram:
- Sequence Diagram:
- Sequence Diagram:

### Neil Raji John
- Conceptual Class Diagram:
- Detailed Class Diagram:
- Sequence Diagram:
- Sequence Diagram:

### Ricky Paul
- Conceptual Class Diagram:
<img width="800" alt="conceptual drawio" src="https://github.com/user-attachments/assets/000c09b2-51b2-4950-8f8f-a206e5980024" />
- Detailed Class Diagram:
<img width="800" alt="detailed drawio" src="https://github.com/user-attachments/assets/882be9df-5b83-4298-9ed4-3afbb2ae883a" />
- Sequence Diagram:
<img width="800" alt="sequence1 drawio" src="https://github.com/user-attachments/assets/a49890c0-12c2-4bba-84eb-a0a4da61a9d5" />
- Sequence Diagram:
<img width="800" alt="secquence2 drawio" src="https://github.com/user-attachments/assets/6a8dc8a8-940c-4928-8487-dad616c87b4a" />

## Agreement minutes with the GTA
* Chosen feature being the prioritizer + Claudia AI Chatbot Feature
* The Page reflect the storyboards more accurately
* Keep the project tab up to date
* Better UX design for User Friendliness

## [Technology Used](https://github.com/rainy115/Classinator/wiki/Technology-Used)



## [Software Reuse](https://github.com/rainy115/Classinator/wiki/Software-Reuse)
