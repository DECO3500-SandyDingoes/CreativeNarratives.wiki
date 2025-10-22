The design should be guided by https://designforlocation.org/framework.html

# Initial Domain: Social Art 

our starting domain social art 

# Initial Problem Space 
talk about liminal spaces 

# Research on Liminal Spaces 
What we found and what was interesting 

the potential high level spots in brisbane we looked at - street, parks, between buildings etc 
what could 



# Final Problem Space - Community 
Chose to use liminal space as a grounding point to focus on how we can connect communities 



# Research into Existing Projects 
We looked ot exisiting social art projects that aim to connect communities for inspirations of  and what we could draw from them. Why and what worked or didn't that could be used to inform our project. The focus is to look at projects that facilitates an experience. People who are not necessarily looking for anything, but will spontaneously stumble upon the project and through interacting feel more conencted to the place/people and community around them.


## [Before i die wall](https://www.candychang.com/beforeidie/ ) 
(you can just copy paste images into here so coooool 😮 )

- Started off as an experiment in an abandoned house, and is now a global movement (replicability is important , making it a framework for others to use in other spaces to connect people) 
- Became a community area: people donated chalk & moderation, washing board . are felt more safer to be around 
- Anonymity - people felt comfortable to write whatever even when it’s normally considered private and in some cases deeply personal information. 
- Feeling connected on a deeper level – as people are sharing specific experiences/goals  
- Destigmatizing death
![Before i die wall - house](img/BIDWall1.png)
![Before i die wall - closeup](img/BIDWall2.png=20x20)


## [Hello Lamp Post](https://www.playablecity.com/projects/hello-lamp-post/ )
- QR codes on normal physical infrastructure: bus stops, post box, benches lamp posts. 
- Mundane objects – isn't scary to interact with 
- Giving back to the community – on parking meters instructions on how to pay for parking
- What we take from it: people have full autonomy on if and how much they want to interact with it. 
![HLP QR on postbox](img/lampost1.png=20x20)
![HLP QR on tree](img/lampost2.png=20x20)


## [Pulse of the City](https://www.trendhunter.com/trends/pulse-of-the-city)
- Giant cartoonish heart detects your heartbeat through your palms and generates  music 
- Played through speaker so fosters engagement to surrounding people 
- Creating a fun sensory experience – something we'd like to bring to our approach
![Hand holding pulse of the city installation](img/pulse_city.png=20x20)


# Ideation 
brainstorm different ways we can connect communities 
sketching maybe paste miro board into here
use presentation ideas 


# Sites
We had multiple potential spaces that we looked at iniitally that had these liminal spaces. 
- West End Waterfront
- Kangaroo Point Cliffs
- Norman Creek Pathway
- Places on UQ campus 


# The People 
## Chosen Site
### Norman Creek Observations 
Walked along the Norman Creek Pathway between 1600 – 1730 
**Goal**: Understand who uses the area and how they interact with different spaces, in order to identify suitable locations for the installation.
![observation-corridors](img/site_observation1.jpg=20x20)
![observation-graffiti wall](img/site_observation2.jpg=20x20)
![observation-overpass](img/site_observation3.jpg=20x20)
![observation-sewage flow](img/site_observation4.jpg=20x20)


Observed a steady flow of runners, commuters, cyclists and dog walkers. Most stayed on the main paths; only a few cut across or paused to photograph the graffiti or watch nearby soccer games.
Two main patterns emerged:
- Leisurely visitors – people strolling and taking in the surroundings.
- Purposeful passers-through – commuters or runners, often on phones or wearing headphones, showing limited engagement with the environment.
Overall, the site works as a dynamic corridor with small pockets of casual observation. Any design intervention should:
- Respect the established graffiti culture
- Avoid disrupting the daily flow of commuters and recreational users


### Interview on Values
use presentation slide content 

### Chosen Context - Ekibin Park Overpass 
![map view chosen site](img/site_chosen_aerial.png=20x20)

The site is a large greenspace that looks onto an overpass for the pacific motor way. It is located along a stretch of the Norman Creek pathway, pathway which connects Annerley and Greenslopes and passing the Greenslopes bus station. The overpass sits above the Ekibin Park Street Art Wall, a council designated legal spray and graffiti zone. The pathway supports a range of pedestrian and cyclist traffic to supporting areas

![chosen - under overpass](img/site_chosen1.png.jpg)
![chosen - overpass front view](img/site_chosen2.png.jpg=20x20)

We chose the space beneath the bridge as our focus area, beside the drainage channel. The underside is an active graffiti spot, and some people occasionally cut through to view the artwork. It’s only a slight detour from the main path, so it won’t interrupt traffic or [displace graffiti artists](Ethical-Considerations#graffiti-culture). The location stays visible enough to invite discovery while letting visitors choose their level of engagement.

## Cultural Probes 

## more interviews done 



# Concept 
Our interactive art installation, [**UNDER.PLACE**](https://under.place/), aims to facilitate sharing of projects, events, news and general happenings in the local area. It does so by providing a medium for people to contribute and view narrations of local experiences and happenings. This supports the creation of a shared narrative within the local community, with the intention of increasing connection and engagement with the community.

# The Prototype 
## Design Implications
The system must support the ability for people in the immediate vicinity (i.e., within viewing distance of the installation) to contribute short text-based narrations, while preventing contributions from people who are not. We achieve this by projecting a code on the installation that must be entered by the user when submitting. The code changes every 5 minutes, preventing later access or access when not at the site.
The system must support the ability for people to write short text-based narrations, while not interfering the street art space below or being in the path of the drainage way which is subject to flooding. To support this interaction, we have developed a simple web application accessible at the URL under.place. The URL is projected by the installation and has been specifically chose to be short and easy to enter. Upon entering the URL the user is presented with a simple text authoring interface where they input and style text with a range of fonts and colours.

## The Installation at the site (Display System)
The physical installation has two major components:
-	A weatherproof compute module, such as a raspberry Pi, with an internet connection and power source. The compute module is responsible for loading data from the cloud service and rendering it into vector graphic output which is then used to drive the projector.
-	A galvanometer-based laser projection system with appropriately high scan angle and kilo points per second (kpps), and relatively low beam divergence. The scan angle would need be large enough to support projection on the bridge surfaces from the mounting location of the projector, and the kpps and beam divergence would need to be appropriate to support the level of detail required to project the styled text onto the bridge.
These components should be mounted high above the ground on the bridge structure to ensure they are protected from the elements (e.g., the site is a drainage way, which can flood during heavy rain) and from passers-by who may cause damage to the system.




## The interface for authoring (Editor System)
Mobile phone - something tangible might be spray painted or abused, it’s a limitation of the location. 
- The design and technical aspects of the mobile interface
- Early Interface user testing using Figma prototype.
- Late interface testing using the prototype.
- Design evaluation
  -How well does our design support the space's narrative
- Validation of Design choices


## Design 
### Concept Sketches of Installation 
Went through different iterations of what we could potentially do 
![Overpass sketch](img/designsketch_installation1.jpg)
![Overpass sketch](img/designsketch_installation2.jpg)

Using this idea
![Overpass sketch](img/designsketch_installation3.jpg)

### Design of Editor
#### Wireframes
#### Final Design 

## Storyboard



# Location for Design Framework 
Used this to guide our design 


# Evaluation and Iterative Design 
Here we evaluate how well the system supports the creation of a shared narrative within a community. Due complexity and feasibility issues with installing a full-scale prototype at the site, we instead build a simulator and evaluation specific version of the prototype.
The evaluation version of the prototype will be temporarily installed at the UQ St. Lucia campus, outside of the Liveris building, during evening hours where there will be increased foot traffic.
We will be looking at how effectively the system captures the attention of people passing by and how well it supports them sharing a short story about their day.


We evaluated using multiple methods, through passive observation and actively through some interviews and getting people engage
Looking at emergent behaviour and 

**Oberservations**: guiding questions 
-	Do they stop to look or look at it while walking past. 
-	Do they stop and interact and engage with the installation. 
-	Is it disrupting/congesting the flow of other people walking. 
-	How long do they engage for 
-	Are people pointing out to friends, taking pictures of it, discussing the words from other’s contributions 
-	Demographic: commuters and group composition (friend groups, alone).
-	Does it create conversation 

**Interviews**

## Iteration 1 
### Feedback 
### Potential Changes
### Improvements Implemented

## Iteration 2 
### Feedback 
### Potential Changes
### Improvements Implemented

## Final Iteration  
### Feedback 
### Potential Changes
### Improvements Implemented


# Future Work 



