# DreamLog – SnoozeScience
**Sleep Smarter. Study Better. Live Better.**

A polished, responsive sleep and study productivity tracker built from the original DreamLog project brief.

## Run the project
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Keep an internet connection available for Chart.js and Google Fonts.
4. Your logs are saved in this browser using `localStorage`.

No build step or package installation is required.

## Features
- Nightly sleep and study logging with automatic overnight duration calculation
- One record per date; saving the same date updates that record
- Pearson correlation coefficient and OLS regression trendline
- Interactive sleep-vs-focus scatter plot
- Weekly sleep debt against an 8-hour baseline
- Data-driven weekly insights
- 90-minute-cycle bedtime estimates
- Caffeine intake log and estimated caffeine half-life chart
- Exam-week study timetable with a protected sleep window
- Printable wellness report (choose Print / Save as PDF)
- Delete records, export a JSON backup, and restore a JSON backup
- Apple-style Liquid Glass interface with dark/light theme toggle (saved in the browser)
- Edit and delete any log; weekly analytics chart; CSV export
- Loading animation and toast notifications; fully responsive

## Demo data
The app starts with 21 sample records so the analytics and charts are populated for a hackathon demonstration. Use **Reset Demo** to restore the sample dataset.

## Important scope note
This is a fully interactive **front-end prototype**. Data persists in the browser where it is entered. It does not currently include a hosted database, user accounts, cloud sync, or a Node/Express API. For a multi-user production deployment, connect the existing UI to a backend and database.

The 90-minute cycle and caffeine calculations are estimates, not medical guidance. Correlation is descriptive and does not prove that sleep alone causes a change in focus.
