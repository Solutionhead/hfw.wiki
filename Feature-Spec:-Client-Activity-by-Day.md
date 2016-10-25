#Overview
The **Client Activity by Day** view shows details the details of activities for a given date and client. The view includes the following information:

* Client name
* Overview of current [week](https://github.com/Solutionhead/hfw/wiki/Glossary#week)'s activities - the following items are not dependent on the selected date.
    * Count of activities completed today
    * Count of activities completed this week `(Siddeeq: this week or last 7 days?)`
    * Progress bar indicating percent complete with different colors representing the different [wellness Areas](https://github.com/Solutionhead/hfw/wiki/Glossary#welness-area]
    * Client's [Habit Plan](https://github.com/Solutionhead/hfw/wiki/Glossary#habit-plan) listed out, grouped by [Wellness Area](https://github.com/Solutionhead/hfw/wiki/Glossary#wellness-area)
    * Client's [Frék Score](https://github.com/Solutionhead/hfw/wiki/Glossary#fr%C3%A9q-score)
    * Client's rank within group for week `(Siddeeq: Is this something you'd like to add?)`
* Details of selected day - the following items are dependent on the selected date
    * List of all activities completed on day
    * Total number of activities completed on day
    * Client's rank within group for day `(Siddeeq: Is this something you'd like to add?)`

##Requirements
- [ ] Enable date to be changed causing data to be requeried
- [ ] Show count of activities completed / goal for each [Wellness Area](https://github.com/Solutionhead/hfw/wiki/Glossary#wellness-area) grouping.

##Dependencies
* [Wellness Log](https://github.com/Solutionhead/hfw/wiki/Feature-Spec:-Wellness-Log)
* [Client Habit Planner](https://github.com/Solutionhead/hfw/wiki/Feature-Spec:-Client-Habit-Planner)