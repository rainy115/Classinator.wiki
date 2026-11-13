1. Documented changes to requirements, design etc. (explicitly mention if nothing has changed)
2. When were they identified? 
3. How did your team accommodate those changes?



## 2026-11-10 - Anoushka Chavan Assignment Class implementation
- Main UI: Updated page.js to load MongoDB assignments onto the calendar and open an assignment in the editor when clicked.
- Routes: Refactored the existing assignments route to use assignment classes for listing and creation. Added an ID route for loading and updating one assignment.
- Architecture adjustment: Next.js couldn’t resolve the assignment code when it was outside the frontend app folder, so I moved it to src/frontend/assignment and updated the imports. (Unuse of backend folder)

## 2026-11-12 - Allison Tran Task Due View Class implementation
1. Database Implementation
- During implementation
- Added database functionality to retrieve assignments and their due dates from MongoDB

2. Task Organization
- During implementation
- Organizes assignments by due date to support displaying upcoming tasks

3. Requirements/Design
- No changes identified
- Existing requirements and design were maintained
