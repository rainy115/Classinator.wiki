1. Calendar View:
> Calendar view was developed using FullCalendar within the [Next.js](http://next.js/) application. The implemented feature includes Month, Week, and Day calendar views, allowing users to switch between different ways of viewing their schedules. Next and Previous buttons allow users to move between dates and the Today button allows them to return back to the current day. Sample events were added to demonstrate how assignments and personal events can appear on the calendar.
* Event Selection: FullCalendar’s eventClick handler detects when a user selects an existing calendar event.
* Date Selection: the dateClick Handler detects when a user clicks an empty calendar date. 
* Add Button: A custom + button was added to the FullCalendar toolbar. The button uses React’s useState to control the visibility of the two options, Add Assignment and Add Event.

2. Add/Edit Assignment Component:
> The Assignment editor pop-up was created as a separate React component that is connected to the calendar’s Add Assignment Button. Its form includes input for the Assignment Name, Course Name, Description, Due Date, Due Time, Priority, Difficulty, Frequency settings, and Notes. The pop-up is a UI prototype so the fields do not save fields or connect to a database yet.
* Assignment Pop-up: The add Assignment option opens the assignment form.
* Assignment Details: Users can enter the assignment name, select a course, and provide the description.
* Due Date/Time: Users can enter the date and time of the due date. Uses input type controls to respectively adapt the input format for the user. 
* Priority + Difficulty: Users can choose the priority from the levels of High, Medium, and Low. They can also set the difficulty on a scale from 1 to 10. Uses a range slider and useState for updating the displayed value. 
* Repeat: A checkbox enables fields for time per day and frequency of days. 
* Notes: Users can add additional notes for the AI assistant to use in order to help with better catered responses based on the assignment provided.

3. Add/Edit Event Component: 
> The Add Event pop-up was developed as a separate React component within the Next.js application and is connected to the calendar's Add Event button. The form includes input fields for the Event Name, Event Date, Start Time, End Time, and Event Description. The pop-up uses React's useState to manage the event name input and supports closing the form by clicking outside of it. The component is currently a UI prototype, so event information is not yet saved to the calendar or a database.
* Event Pop-up: Selecting Add Event from the calendar's + menu opens the event form.
* Event Details: Users can enter an event name and provide a description of the event.
* Date/Time Selection: Users can select the event date, start time, and end time using HTML date and time input controls.
* Pop-up Interaction: The form can be closed by clicking outside the pop-up, returning the user to the calendar view.
* State Management: React's useState manages the event name input and controls the visibility of the pop-up through the main calendar component.
* Styling: A separate CSS module styles the pop-up layout, background overlay, input fields, and Save Event button to maintain consistency with the rest of the application.

4. Tasks Due View: 
> The Tasks Due view was implemented as a React component within the [Next.js](http://next.js/) application and sits below the Calendar view. It displays sample assignments with their titles, courses, and due dates in boxed rows. Assignments are sorted by due date, and users can check a box to mark the task as completed. The task list and calendar use the same React state, so assignments appear as events on the calendar (sample data for now).
* Assignment Display: Each task row shows the assignment title, course, and due date.
* Due-Date Sorting: Tasks are displayed in chronological order by due date.
* Styling: A CSS module styles the boxed task rows, left-side checkboxes, and right-aligned due dates.

5. Timeline View:
> The Timeline View was implemented as a React component within the [Next.js](http://next.js/) application, and is accessed via the “timeline” button on the top bar. It displays all events and assignments in chronological order, giving users an alternate way to see their schedule without looking through the calendar. Each assignment or event entry shows the date/time, title of entry, and type of entry. There is also a “back” button allowing the user to return to the main calendar view. 
* Timeline Button: Allow users to navigate to the timeline view via a button on the top bar.
* Assignment/Event Sorting: Combines a user's events and assignments into one list, sorting them in chronological order.
* Table View: A table with the labeled columns date/time, title, and type is included, with all of the user’s sorted events sitting below.
* Styling: Used a CSS module to style the layout and formatting of the timeline.