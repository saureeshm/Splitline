# Splitline

Splitline is a track pacing simulator. Compare a fast start with an even or faster finish, work through five decisions, print a pace sheet, and time a runner from the finish line.

## Run locally

Open index.html in a modern browser. The simulator, GPX import, practice lesson, pace sheet and stopwatch work without an account. For Strava runs, export a GPX file and import it into Splitline. Direct sync requires a separate server.

## Try it

Select a mile and compare all three strategies. Each uses the same overall time. Check which marker reaches halfway first, then change cadence to see why finish time changes. For race practice, enter a 5:12 goal for 1600 m. A 2:40 checkpoint at 800 m leaves 152 seconds for two laps.

## Implementation

The client uses HTML, CSS, JavaScript, Canvas and browser timing APIs. The green marker follows the selected pacing strategy. The white marker holds a constant speed. The model allocates 48, 50 or 52 percent of elapsed time to the first half. It illustrates the arithmetic of pace and cannot predict physical performance. GPX distances are estimates and elapsed time includes stops.

## Credits

This practice edition follows a runner's project brief. ChatGPT generated the implementation, track drawing code, instructional text and practice exercises. Rewind and Sectora were used for code review.
