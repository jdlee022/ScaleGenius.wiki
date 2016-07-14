## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]
Provide guitar players with a quick reference guide that will display a desired scale in any given alternate tuning.

#### Audience
[who is this app targeting?]
Guitar players who practice with scales.

#### Experience
[how will your users interact with this app?]
Users will first select their desired display settings for the fretboard and then reference the screen while they practice.

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
home screen - displays fretboard and notes corresponding to chosen settings
settings screen - may refer to other screens for selecting scales and tuning
help screen - explanation, other references such as the circle of fifths

#### External services
* [list which APIs or external services will your app use?]
none :)

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]

Navigation Controller -> Collection View (displaying fretboard) -> Table View (settings)
* View Controllers
  * [list all view controllers you will need]
See above
* Other Classes
  * [list any other classes you will need]

3 custom cell classes: keyCell, scaleCell, tuningCell

#### Data models
* [list all Parse data models your app will need]
none

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]
1. Set up view controllers
2. set up required pickerviews in Settings tableviewcontroller
3. save settings with NSUserDefault
4. Build array of notes to be displayed on the fretboard using Setting values

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
1. Set up collection view to display fretboard as background image
2. Arrange icon postions on fretboard
3. Display notes corresponding to string tuning
4. Display only scale notes
5. create Help View Controller

#### Week 3
* [goals for the week]

5. Extra stuff to add:
1. Hide certain buttons corresponding to scale/key using arrays
2. add intervals to the button
3. highlight the root note
4. display only selected intervals of scale

#### Week 4
* [goals for the week, should be finishing all core features]

continue working on adding extra features

#### Week 5
_starting the polish_
* [goals for the week]
polish UI

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)