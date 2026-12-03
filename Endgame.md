## Takeaways From UX Design
### How UX Refined Our Product
**Claudia AI Assistant Interface**
- <img width="571" height="347" alt="Screenshot 2026-12-03 101452" src="https://github.com/user-attachments/assets/ae192f37-38a6-443e-b050-e502e8fd168f" />

* The Claudia AI assistant was added to the Upcoming Deadlines section through an easily accessible button. Clicking the button opens a popup containing three preset questions that users can select to get help organizing and prioritizing their assignments. The interface also includes loading and error states to provide feedback while the assistant processes a request.
- **UX improvement:** The popup keeps Claudia accessible without requiring users to leave their current page. Preset questions also make the feature easier to use because users do not have to come up with a prompt themselves. Loading and error messages help users understand what is happening instead of leaving them unsure whether their request was submitted.

**Upcoming Deadlines and Task Organization**
<img width="800" alt="UpcomingDeadlines" src="https://github.com/user-attachments/assets/e98a8dcb-5908-4b56-b6ca-1c01326765d9" />

* The Upcoming Deadlines section organizes assignments by their due dates so users can quickly identify which tasks need their attention. This gives users a more focused view of their workload instead of requiring them to look through every item on the calendar.
- **UX improvement:** Organizing assignments by due date helps users prioritize their work and makes important deadlines easier to recognize. It also provides a quick way to check upcoming tasks without navigating through different pages.

**AI-Powered Assignment Priority Ranking**

- <img width="800" alt="PriorityList" src="https://github.com/user-attachments/assets/f2237436-4493-4ed0-b299-06a155886f8e" />


* The Priority Ranking list helps users decide which assignments to focus on first. When a user selects “Help me plan my study time,” Claudia reviews unfinished assignments and generates an ordered list using the assignment details. Each item shows its rank, assignment name, course, and due date. Hovering over the “i” icon reveals why the assignment received its ranking. The list is saved to MongoDB so it remains available later.
- **UX improvement:** The ranked list makes it easier to choose a next task without manually comparing deadlines, priority levels, and difficulty across assignments.

### Problems During Design
**Problem 1: Supporting Repeating Assignments**
* Problem: The original assignment design did not fully account for assignments that repeat on a regular schedule. Users needed a way to set assignment frequency instead of manually creating each occurrence.

* Design solution: The team needed to update the assignment recording process to include frequency settings. This could involve adding a settings section or bar to the Add/Edit Assignment interface.

*  <img width="500"  alt="Screenshot 2026-12-03 102615" src="https://github.com/user-attachments/assets/38efb389-e6a0-48df-91a3-80175e20b6b1" />


**Problem 2: Filtering the Timeline by Date Range**
* Problem: The original timeline view did not provide users with an easy way to view assignments and events within a specific timeframe. Showing everything from the current date onward could make it harder for users to focus on a particular period.

* Design solution: The team incorporated "From" and "To" date fields into the Timeline View design. This allows users to select a timeframe and view only the assignments and events relevant to that period.

* screenshot of timeline view design diagram showing the "from" and to" fields


## Software Design & Implementation
### Storyboards:

User Story 2.1 Storyboard

<img width="800" height="600" alt="2.1 Storyboard" src="https://github.com/user-attachments/assets/aa2d5806-b18f-4968-aee7-d32a8864607a" />

User Story 2.2 Storyboard
<img width="800" height="600" alt="2.2 Storyboard" src="https://github.com/user-attachments/assets/63dcf2ab-8cc8-444a-887c-a43e2b46d6b9" />

User Story 2.3 Storyboard
<img width="800" height="600" alt="2.3 Storyboard" src="https://github.com/user-attachments/assets/fdaffe2d-cc9a-4cfa-91d7-e2c9255a6bd3" />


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

### Shiv Kumar -- Skills and Prompting:
* Made prompt for systems
* Made prompt for 3 skills
* Edited Ricky’s part to support asking for the 3 skills

### Neil Raji John -- AI JSON Request Builder:
* Built JSON request packet for Claudia
* Added input validation and formatted assignment and event data
* Connected JSON request builder to Claudia's prompts

### Ricky Paul -- Claudia API Routing + Prompting/Context (100%)
* Set up Gemini API client
* Connected the Claudia UI to the Gemini API
* Provided the model with context on assignments and events
* Wrote the model system prompt for custom questions


### Anoushka Chavan
- Conceptual Class Diagram:
<img width="800" alt="Conceptual class diagram" src="https://github.com/user-attachments/assets/a40dd2e2-797c-4de7-8117-e3a4b3d7cc29" />


- Detailed Class Diagram:
<img width="800" height="816" alt="Detailed Class Diagram" src="https://github.com/user-attachments/assets/360bb3dd-48bb-4be0-b9a1-4a6c83d6b1c1" />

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
<img width="758" height="409" alt="01_conceptual_class" src="https://github.com/user-attachments/assets/0f3a1cdf-23e7-4db3-902e-5a16cd33c510" />

- Detailed Class Diagram:
<img width="1013" height="575" alt="02_detailed_class" src="https://github.com/user-attachments/assets/49b5eec6-1663-4003-af29-919d4e147f63" />

- Sequence Diagram:
<img width="3595" height="2265" alt="03_preset_study_plan" src="https://github.com/user-attachments/assets/db293b48-4fc9-4938-9c6e-4d1b91cc3296" />

- Sequence Diagram:
<img width="3595" height="2075" alt="04_custom_question" src="https://github.com/user-attachments/assets/d1428b35-050b-4cba-ba13-8e6219c4c891" />

### Neil Raji John
- Conceptual Class Diagram: 
<img width="1654" height="1414" alt="image" src="https://github.com/user-attachments/assets/2a432cf1-7e98-42dd-8ea1-77420ca6152b" />

- Detailed Class Diagram: 
<img width="1192" height="1492" alt="image" src="https://github.com/user-attachments/assets/8538e8db-7bea-4d00-83cd-faf63894bbb2" />

- Sequence Diagram: 
<img width="1732" height="1018" alt="image" src="https://github.com/user-attachments/assets/3e0ca938-2f0f-44d9-9696-7d5b81b32213" />

- Sequence Diagram: 
<img width="1718" height="1140" alt="image" src="https://github.com/user-attachments/assets/00e59084-4124-499c-a6f3-ca18da5bc584" />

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
