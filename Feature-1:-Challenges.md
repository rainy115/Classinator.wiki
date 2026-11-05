# Challenges

1. One challenge was keeping the Tasks Due list and FullCalendar events synchronized. We addressed this by storing assignment data in the calendar page's React state, deriving calendar events from that data, and passing the same tasks and completion handler to the Tasks Due component.

2. We also needed consistent date handling: due dates are stored in a format that can be sorted and used by FullCalendar, then formatted for display in the deadline list. Styling the task rows required keeping the assignment details on the left and the due date right-aligned while allowing the rows to fit different screen widths.

3. One issue we ran into with the Timeline View was getting the dates and times to display correctly, as the original calendar events only included dates without specific times. To fix this we now had the sample events include specific times, and set assignments without a preset time to 11:59 PM, so everything could be sorted correctly and displayed in the right chronological order. 