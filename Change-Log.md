1. Documented changes to requirements, design etc. (explicitly mention if nothing has changed)
2. When were they identified? 
3. How did your team accommodate those changes?

Change
Type
When identified
How the team accommodated it

planning to make table
## 2026-11-10 - Anoushka Chavan Assignment Class implementation
- Main UI: Updated page.js to load MongoDB assignments onto the calendar and open an assignment in the editor when clicked.
- Assignment form: Updated addAssignmentPopup.js to create and edit assignments through the API.
- Routes: Refactored the existing assignments route to use assignment classes for listing and creation. Added an ID route for loading and updating one assignment.
- Assignment classes: Added the all necessary class files into new src/frontend/assignment. 
- Architecture adjustment: Next.js couldn’t resolve the assignment code when it was outside the frontend app folder, so I moved it to src/frontend/assignment and updated the imports. (Unuse of backend folder)