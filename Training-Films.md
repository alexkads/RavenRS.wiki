# Training Films

`ravenrs::movie` makes a film of your app with no pixels in it. It stores what the app drew, so the film stays sharp at any zoom and a minute costs kilobytes instead of megabytes.

- **Recorded by a script.** It runs the real app, needs no GPU, and clicks by the names screen readers see. When the screens change, run it again.
- **Edited on a timeline.** Cuts, speed, callouts, captions, spotlight and zoom in `MovieEditor`, all non-destructive.
- **Interactive.** `MoviePlayer` has chapters and steps that wait for the viewer's click, with sounds and voice computed at play time.
- **Answers questions.** `MovieAssistant` and `MovieChat` open the film at the moment that answers what someone asked.
- **Reports bugs that show what happened.** `FlightRecorder` and `BugReporter` keep the recent past of the app the same way.

Raven Finanças ships six films, about 16 minutes in all at about 700 KB. See [`crates/ravenrs-movie`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-movie) and [`examples/movie-editor`](https://github.com/alexkads/RavenRS/blob/master/examples/movie-editor).
