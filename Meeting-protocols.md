### Brainstorm meeting 1
The first meeting of this project. In this meeting we got to know the team members a bit better, discussed our backgrounds and what our individual strengths are, and what each person can contribute to the team. 
We then went on to brainstorm potential project concepts to develop on in our assignment. Some idéas that were spoken about were:
* A simulation of the trolley problem, but with an automotive spin
* Building on the research presented in lectures, on ways that AV's can indicate their intention to stop, but instead in a more complex traffic situation with multiple vehicles
* Communication between pedestrians and AV's; how can a pedestrian communicate to an AV and how will they show that it has been received?
* Exploring the interface design of AV's in a parking scenario and how it affects user trust.

Lastly, we made a to-do list, of which an updated and more accurate version can be found on the "Next steps" page.


### Meeting 2
During this meeting the team focused on getting all members up to speed on the technical aspects, like running the software on our computer, installing and learning to use git. Being a crossfunctional team, we have different levels of experience with these kinds of tools, and this meeting was a good opportunity to share knowledge on that and build a foundation for future work on the project.

We also delved deeper into the ideas that we had come up with at the previous meeting, and chose the option that aligned most with the interests of the team members. We chose to move further with the parking scenario, for a few different reasons:
* This is a funcitonality that certain cars on the market already have, making it a highly relevant topic
* We want to create something that could provide a possible design solution to a problem, not just a simulation of a known problem (like the trolley problem idéa for example)
* Some team members have personal experience with the parking scenario, giving us more insight into the situation and emotions experienced during it.
* The project is easy to comprehend and has a suitable scope given the time frame of this course

### Meeting 3
-things done outside of meeting:
Last week the wiki was given more structure and is expanded. We also delved more into the book. one UI design was given more shape in Figma, this can be implemented into unity in the upcoming days. Also a script was made to switch environments when given a trigger inside Unity. We are looking into path following.

-meeting outcomes
We need a more defined test. We already have parallel parking scenario. 4 paths can be developed. the environment will stay the same. 1 of them will be that the car is driving slow from one side of the road, one of the fast from the same side. The third and fourth will be from the other side. There is a possibility to give the car a response voice using AI. This could be placed next to the simulation. 

For now we have 3 different UI scenario. One without any UI, one with a top view of the car with the path and one with a voice that gives the car more personality. 

Points of actions
-building environment (Frank) 
-path following (Ralph)
-talking car (Ralph)
-dashboard UI implentation in Unity (Walter)
-more research put into the wiki (Lisa)


### Meeting 4
Ralph was working with the talking car, making use of chatDID. This will create a ''talking'' car. 
Frank was working on the scenarios, with triggers so a new scenarios could be started, only moving peds and cars should be added.
Walter finished implementing the dashboard in the car in Unity.
Lisa was sick and thus could not start the literature research.

We have 4 scenarios; each side of the road have 2 scenarios. These have slow, normal parking velocities.


Points of actions
* Path following
* Camera should be added on the dashboard (and maybe path of the car when parking)
* Literature research
* Talking car needs a better prompt to ensure better responses

### Meeting 5
Lisa has been working on research, collecting articles and key points that could be interesting to our project theme. Ralph has made progress on the "talking car", developing a prompt for the genAI we are using. Ralph also worked on path following, so the car can currently follow a path but some issues remain regarding backing. Walter added the top view camera to the UI branch. Frank added information prompts for when the user stops the automation or when a parking is successful. During the meeting we discussed our progress, and what needs to be done until next week. We are planning on asking during the next teaching session if our current project scope is living up to the expectations of the course, or if additional complexity should be added. The to-do list can be found on the Next Steps page.

### Meeting 6
Lisa and Walter continued with the literature research. They found several good research about trust and autonomous vehicles
Frank added the line in the world model on the road, to have an indication on where the car is going n the top down camera.
Ralf worked on making the car drive backwards on the way points. The code should work but has not been tested yet. 

### Meeting 7
The whole team worked together to combine the progress that has been made on the separate branches into one, complete simulation. The concepts were talked through and the events and variations in the simulation were specified and documented in the wiki. More complexity and realism was added to the simulation environment. Finally the simulation was tested with all components included. 


