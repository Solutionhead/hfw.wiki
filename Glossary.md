The following describe the language to be used in creating and describing the application. This helps eliminate confusion by keeping a common language for discussing and coding the app.

> Siddeeq: If you use any different terms from what is listed here, please make a note of our invalid term so we can match.

##To be named:
* Fréquency Level - A rating based on the total number of points assigned to a Fréq's plan. 
    * 1 Heart - ...
    * 2 Heart - ...
    * 3 Heart - ...
    * 4 Heart - ...
    * 5 Heart - ...

##Activity
An **Activity** is the actual task or objective assigned to the client. For example, `Push-ups`, `Walk/Jog`, `Meditation`, and `Eat no sugar` are all activities. Activities are [defined](https://github.com/Solutionhead/hfw/wiki/Feature-Spec:-Manage-Activies) by the HFW administrator. Activities consist of a `Name` and refer to a [Wellness Area](https://github.com/Solutionhead/hfw/wiki/Glossary#wellness-area) and [Activity Type](https://github.com/Solutionhead/hfw/wiki/Glossary#activity-type).

##Activity Type
An **Activity Type** is a tag used for classifying [Activities](https://github.com/Solutionhead/hfw/wiki/Glossary#activity) as one of the following values:

* Cardio
* Flexibility
* Strength
* Mindfulness
* (Others to be defined)

##Activity Units
Activity Units give context to the `Quantity` to be performed on a [Habit Plan](https://github.com/Solutionhead/hfw/wiki/Glossary#habit-plan). Values include:

* Reps
* Breaths
* Miles
* Minutes
* (Others to be defined)

##Fréq Score
To be defined.

##Habit Plan
A **Habit Plan** is a series of unit-quantified activities and corresponding goals which a HFW coach [assigns](https://github.com/Solutionhead/hfw/wiki/Feature-Spec%3A-Client-Habit-Planner) to all clients. This plan is at the core of the HFW Habit Tracking App. It is the framework for which all client activities are logged and evaluated.

###Sample Habit Plan
```
Activity: Push-ups
Quantity: 10
Units: Reps
Weekly Goal: 3
```

This habit would be translated as:
> Complete 10 Push-ups, 3 times a week.

##Week
For the purpose of the HFW system, a week spans Monday through Sunday.

##Wellness Area
Categorization used for obtaining balanced wellness. Values include:

* Fitness (20%)
* Nutrition (30%)
* Mindfulness (50%)