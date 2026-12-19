# Study Split

[Open the planner](https://malakmourad-wq.github.io/study-split/) · [View the source](index.html)

Study Split turns a list of subjects into a timed checklist. Change a study block or a break and see when you’ll finish.

## Plan a session

1. Choose a start time and a break of 0, 5, 10 or 15 minutes.
2. Add up to eight subjects. Give each one 1 to 240 whole minutes.
3. Check off subjects as you finish them. Use **Print plan** to keep a copy before you refresh or close the page.

## Example

Start at **11:30** with 15-minute breaks. The planner adds a break between each pair of subjects, so four subjects need three breaks.

| Subject | Study time | Minutes |
| --- | --- | ---: |
| C++ practice | 11:30–12:15 | 45 |
| Calculus | 12:30–13:00 | 30 |
| Physics | 13:15–13:50 | 35 |
| Electrical engineering | 14:05–15:05 | 60 |

That’s **170 minutes of study** and **45 minutes of breaks**. Change the breaks to 5 minutes and the finish time moves from 15:05 to 14:35.

## Run locally

Download `index.html` and open it in a browser. The HTML, CSS and JavaScript are all in one file. The planner runs offline and keeps the current session in memory. Reloading restores the example.

## How it works

`makePlan` counts minutes from midnight and inserts breaks between subjects. `clock` formats the times and adds a day marker when a session runs past midnight.
