1. Documented changes to requirements, design etc. (explicitly mention if nothing has changed)
2. When were they identified? 
3. How did your team accommodate those changes?

## Change Log

| Date | Contributor | Change Type | When Identified | How the Team Accommodated It |
|---|---|---|---|---|
| 2026-11-10 | Anoushka Chavan | Main UI | During implementation | Updated `page.js` to load MongoDB assignments onto the calendar and open assignments in the editor when clicked. |
| 2026-11-10 | Anoushka Chavan | API Routes | During implementation | Refactored the assignments route to use assignment classes for listing and creation. Added an ID route for retrieving and updating individual assignments. |
| 2026-11-10 | Anoushka Chavan | Architecture Adjustment | During implementation | Moved assignment code into `src/frontend/assignment` because Next.js could not resolve code outside the frontend app folder. Updated imports accordingly. |
| 2026-11-12 | Allison Tran | Database Implementation | During implementation | Added database functionality to retrieve assignments and their due dates from MongoDB. |
| 2026-11-12 | Allison Tran | Task Organization | During implementation | Organized assignments by due date to support displaying upcoming tasks. |
| 2026-11-12 | Allison Tran | Requirements/Design | No changes identified | Existing requirements and design were maintained. |
| 2026-11-12 | Ricky Paul | Timeline Database Functionality | During implementation | Connected timeline view to MongoDB to load in real user assignments and events. |
| 2026-11-12 | Ricky Paul | Timeline View UI/Logic | During implementation | Added "To" and "From" fields to the timeline view UI, allowing users to view their timeline of events and assignments from a specific timeframe. On default, the timeline shows events and assignments from the current date onwards. |
| 2026-12-01 | Allison Tran | Claudia UI Implementation | During implementation | Created the Claudia assistant interface, including the Ask Claudia indicator, popup overlay, three preset questions, loading and error states, and response display. Added styling and integrated the component into the Upcoming Deadlines view. |
| 2026-12-01 | Ricky Paul | Claudia API Routing | During implementation | Connected the Claudia popup to Gemini through /api/claudia which calls Gemini through GeminiClient and sends the answer back to UI. |
| 2026-12-01 | Ricky Paul | Claudia Prompt Context | During implementation | Supplied assignment and event information to the model system prompt, filtering out any already completed events/assignments as well. |
| 2026-12-2 | Anoushka Chavan | Main UI | During implementation | Updated `page.js` to include a sidebar that shows the rest of what was expected in our storyboard. |
| 2026-12-2 | Anoushka Chavan | Prioritizer | During implementation | Added the Prioritizer UI component as a list of all ranked courses for the calendar based on Claudia's response. |
