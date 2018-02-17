Dear [**@vvv-school/vvv18-students**](https://github.com/orgs/vvv-school/teams/vvv18-students), after several days of hard work :muscle: you reached the final frontier :boom::star2:

As a final task, we would like you to develop a **complete demo to run on the robot** that requires reusing all the components you have studied at the VVV18 school, regarding **Kinematics**, **Dynamics**, **Computer Vision** and/or **Event Based Vision**, **Machine Learning**.

You will be working in **3 teams** that will compete to win the first prize for the most awesome and effective demo. 

:video_game: Let's start the competition :video_game:

## Demo Requirements
The project should include most of the topics that you have studied during your days @ the winter school.
As a shared topic, we chose to have an interactive scenario where:
1. The user shows two objects to the robot and asks him to indicate one (this can be done either by spoken command - [Vadim](https://github.com/vtikha) will help - or simply via RPC).
1. The robot classifies them and points to the correct object.
1. In order to get the feedback from the user, the robot performs a high-five or low-five gesture. The user should evaluate the reply given by the robot. If the answer was correct he taps the hand of the robot correctly (on the plam), otherwise he touches the hand in another direction (the back or the side). At this point, the robot manifests some behavior to simulate happiness or sadness. 

To implement this scenario you can recruit:
- **Vision**: segment the objects in the scene. Here you can use either the assignment from the Vision day (Black iCub) or the one from the event-driven day (Purple iCub).
- **Object classification**: classify the objects provided by the user.
- **Kinematics**: point to the correct object.  
- **Dynamics**: produce a low-five and/or high-five and estimate the force the user applies to the hand. The low-five and high-five do not need to be dynamical: it is sufficient if the robot goes to a predefined position. Use the dynamic libraries to compute the external force and detect the direction in which the user "taps" the robot.
- Create various behaviors for the correctness of results.

## Team Leaders
- :wolf::bear::tiger: Three team leaders will be identified resorting to the [**final ranking**](../blob/master/final-gradebook.md). With more than three possible candidates, we will proceed with [**drawing**](../blob/master/scripts/draw-team-leaders.py).
- :point_right: The team leaders have to **choose the color :blue_book::green_book::orange_book: and the members 👥** of their team. The selection will take place according to the ranking and/or the drawing order, _one member per team at time_.
- :sparkles: Team leaders are also _GitHub team maintainers_ with these [**permissions**](https://help.github.com/articles/giving-team-maintainer-permissions-to-an-organization-member).
In particular, they will start the activities by [adding their members to the team](https://help.github.com/articles/adding-organization-members-to-a-team).
- :construction_worker: They have to **coordinate the team tasks** with the help of their assistants.
- :chart_with_upwards_trend: They have to **present the final demo** the last day, with a brief talk, on behalf of the team.

:warning: Don't worry, leaders can delegate these activities to other team members :wink:

## Teams
- :blue_book: 👥 [**@vvv-school/vvv18-team-blue**](https://github.com/orgs/vvv-school/teams/vvv18-team-blue)
- :green_book: 👥 [**@vvv-school/vvv18-team-green**](https://github.com/orgs/vvv-school/teams/vvv18-team-green)
- :orange_book: 👥 [**@vvv-school/vvv18-team-orange**](https://github.com/orgs/vvv-school/teams/vvv18-team-orange)

## Repositories
Each team has _write access_ to its own **private** repository :lock: (no way to steal competitors' technology then :smirk:):
- :blue_book: :computer: [**vvv-school/vvv18-demo-team-blue**](https://github.com/vvv-school/vvv18-demo-team-blue)
- :green_book: :computer: [**vvv-school/vvv18-demo-team-green**](https://github.com/vvv-school/vvv18-demo-team-green)
- :orange_book: :computer: [**vvv-school/vvv18-demo-team-orange**](https://github.com/vvv-school/vvv18-demo-team-orange)

:warning: Please, use your team repository to collect the whole amount of work you are going to produce in terms of _code_, _documentation_, _issues_, _wiki_, _diagrams_, _discussions_, _website front-end_...

At the end of the contest, the repositories will be made public 🔓:globe_with_meridians:

## Booking system
We have made available a [**booking system**](Robot-booking) where teams can reserve time slots to test their code on the 🤖

## Evaluation Criteria
In descending priority order:

1. How **the 🤖 behaves** (e.g. efficiency, stability, robustness, number of behaviors) on the whole in response to teachers' inputs.
1. How **every module** of the architecture performs alone.
    - Which **technology** did you use? Is it a brand new piece of software or did you learn how to re-use a pre-existing tool?
    - What are the current **limits**? To which extent your module is supposed to work?
1. Is there any **contingency plan** to handle unexpected failures and showcase at least single functionalities?
1. Quality of introductory **presentation**.
1. How the repository is organized in terms of **code**, **documentation** and **Git workflow**.
1. Possibly, teachers will [**review your team's code**](https://help.github.com/articles/about-pull-request-reviews).