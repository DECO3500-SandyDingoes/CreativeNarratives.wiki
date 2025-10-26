# Promotional Material

**Tradeshow Poster**

The poster outlines our problem space, concept and design iterations.

![conference poster](img/Poster.png)

[The poster design iterations can be found here](Ongoing-Design-Documentation#poster-draft)

**Prompt Cards**

The prompt cards helped people with finding topics to post about during evaluations and tradeshow.

<div style="display: flex;">
  <img width="49%" src="img/tradeshow_promo.jpeg">
  <img width="49%" src="img/promptcard.png">
</div>

# Problem Space and Project Overview 
**Problem Space** 

People often struggle to connect with their local community, especially when they first move to an area. Staying informed often requires actively seeking and joining specific social media groups. These requirements can exclude people visiting the area, people with limited digital literacy, and people who don't use social media platforms. 

Traditional tools like community noticeboards limit who can contribute, due to material availability, access restrictions, and environmental factors. 

Across cities, marginalised zones have become lost opportunities for connection and community engagement.

**Concept** 

A public interactive art installation designed to support emergent community storytelling and local awareness through a slow localised stream of short textual posts.

People can share thoughts, ideas, projects, events, advertisements, anything that fits in a short text block. Others in the area can then see what has been shared while passing by on their daily walk or commute.

The installation will be a laser projection onto the underside of the Ekibin Park South overpass along the Norman Creek Pathway. People passing by can use a simple mobile-first web interface to author content. Publishing content requires a connection code that refreshes every 5 minutes, ensuring that only people physically present can contribute. 

The work enables both same-place same-time, and same-place different-time interactions, allowing people to connect with others who are currently present or those who have passed through before them. It fosters genuine community connection and presence, supporting meaningful interaction in the local community, beyond traditional social media platform norms. 

## Research and Discovery

We reviewed a range of [academic studies](Ongoing-Design-Documentation#academic-studies) on user-centered digital art, influence of physical context, creative and collaborative public spaces, playful digital interventions, tangible user interfaces, socially engaged art. This lead to design implications around participation, feedback, context, scale, roles, agency, ownership, just to name a few. 

We also looked at [existing solutions](Ongoing-Design-Documentation#Research-into-Existing-Solutions) and [social art projects](Ongoing-Design-Documentation#Research-into-Existing-Projects---Social-Art) to draw inspiration for our project, what were the constraints and how it facilitated in connecting communities. 

<div style="display: flex; gap: 10px">
<img align="right" width="30%" src="img/BIDWall2.png">

<img width="30%" src="img/lampost1.png">
<img align="right" width="40%" src="img/pulse_city.png">
</div>


We explored [multiple sites](Ongoing-Design-Documentation#Sites) and chose [Norman Creek Pathway, under Ekibin Park overpass](Ongoing-Design-Documentation#chosen-context---ekibin-park-overpass) as we had access to the area and people
To establish values around community awareness and narrative we conducted an [initial interview](Ongoing-Design-Documentation#initial-domain-social-art) early in the project, followed by 3 [onsite interviews](Ongoing-Design-Documentation#interviews) once we had selected a location.

During our site visits, we made [observations](Ongoing-Design-Documentation#Norman-Creek-Observations) about how people used the space and interacted with the environment. From these visits, we identified several potential areas for our project and eventually chose the [Ekibin Park overpass](Ongoing-Design-Documentation#chosen-context---ekibin-park-overpass) as our focus.

<div style="display: flex; flex-wrap: wrap; gap: 10px">
  <img src="img/site_observation1.jpg">
  <img src="img/site_observation3.jpg">
</div>

The Design for Location framework helped bring our attention to under-considered aspects of the project. This included helping us to identity that while we had established strong foundations, we lacked a clear vision for the actual experience. Applying the framework we [established core aspects of the experience.](Ongoing-Design-Documentation#framework-design-for-location)

We deployed [cultural probes](Ongoing-Design-Documentation#cultural-probes) to test the foundational assumption that people would be intrested in interaction with others via collaborate public art pieces.
<img src="img/probes_setup.png">

## Ideation

From our findings we sketched different [concepts](Ongoing-Design-Documentation#Ideation)

<img src="img/Vision Board - Frame 1.jpg">

We sketched out and the installation and editor

<div style="display: flex; gap: 10px">
  <img width="25%" src="img/designsketch_installation1.jpg">
  <img width="25%" src="img/designsketch_installation3.jpg">
<img width="50%" src="img/storyboard2.jpg">
</div>

<div style="display: flex; gap: 10px">
<img align="left" width="40%" src="img/wireframe2.jpg">
  <img width="60%" src="img/design_mobile.png">


</div>

From here we solidified our [direction](Ongoing-Design-Documentation#core-idea) We initially decided to use a QR code (as shown in storyboard) that changed every 5 minutes so that interaction was only possible while physically in the space, but later changed this to a PIN-based system.

<div style="display: flex; gap: 10px">
    <img width="40%" src="img/final-concept-sketch.jpeg">
  <img width="60%" src="img/design_mobile2.png">
</div>

As a limitation of the space, we decided to not have anything [tangible](Ongoing-Design-Documentation#the-interface-for-authoring-editor-system) and opted of an online editor, however [future work](Ongoing-Design-Documentation#tangible-and-on-site-interactions) could expand to having a tangible interface on site


## Evaluation and Iteration
![Iteration 1 overview image](img/first_iteration.jpg)

*First prototype iteration*

After implementing the initial design as a functional prototype, we went through an iterative cycle of evaluation, reflection, and redesign. Each iteration was guided by user values and theories of awareness, slow technology, and the [Design for Location Framework](https://designforlocation.org/).

Due to the nature of the site and the expensive technology installation required, we were unable to conduct a full-scale evaluation at the site. Instead, we adapted the prototype to work on commodity projectors and conducted focus-group evaluation sessions in multiple simulated contexts. 

## Iteration 1 

The [1st evaluation](Ongoing-Design-Documentation#evaluation-1---spatial-context) of the prototype tested whether people would naturally stop and interact without being prompted. The installation was positioned in a transitory campus space, similar to our project’s spatial context.

<div style="display: flex; gap: 10px">
  <img width="40%" src="img/eval_site_liveris_lift_2.jpeg">
</div>

During this evaluation, there was [limited engagement](Ongoing-Design-Documentation#social-observations), which resulted in standup feedback that the [2nd evaluation use a focus group](Ongoing-Design-Documentation#evaluation-2---focus-group) and that we experiment with making experience more invitational. 

We did observe emergent social behaviour: such as people pointing out others’ contributions, or asking each other what to add. We also had collected survey responses focusing on if people thought the installaton could increase sense of community. The findings suggest that the installaton was received positively, and that people would come back and interact with it again. 

This stage helped clarify that our system does support social computing focusing on *mutual awareness*.

## Iteration 2

Trying to enhance “same-place same-time” interaction, we restructured the system’s [interaction flow](Ongoing-Design-Documentation#Improved-Implementation). Users now enter the connection code to “reserve” a space on the projection, which then becomes visible and updates as they typed. Others could see the space filling, fostering more real-time awareness and social presence in  [“Giving opportunities to initiate informal communication”](https://dl.acm.org/doi/10.1145/142750.142769).

We also implemented a slight interaction delay, using the principles of slow technology, to encourage reflection and low effort participation. This created a more thoughtful pace, reducing the sense of performance and promoting mindful engagement.

<img width="40%" src="img/eval_GPS_people3.jpg">
<img width="40%" src="img/eval_GPS_people2.jpg">


## Iteration 3 (Final)

Feedback showed confusion about boundaries of content (i.e., where posts start and finish), so we focused on refining visual layout. We explored different arrangements and visual styles for content, resulting in borders being added to text, with slight positioning variation. We also settled on a simple ordered stacking of content, with new contributions at the top/left, so users can easily recognise the most recent contributions.

We also extended the editor keyboard to support symbols as we noticed contributions often contained emoticons. This supports the emergent use of ASCII art for enhanced expression. 

A stylistic choice was made to show empty boxes when people have connected, but not yet written anything, as this supports awareness that someone is nearby and considering contributing.

Participants at this stage understood the [intent](Ongoing-Design-Documentation#Final-Feedback) of the installation, where they related it back to a noticeboard or socialmedia feed.

<img width="50%" src="img/iteration_3_projected.jpeg">

# Functional Prototype 

Side-by-side view of prototype interfaces:

limitation of the space, don't have anything tangible [tangible](Ongoing-Design-Documentation#the-interface-for-authoring-editor-system) so editor system is online, however [future work](Ongoing-Design-Documentation#tangible-and-on-site-interactions) could expand to having a tangible interface on site


![Final iteration overview image](img/final_iteration.jpg)

A short simulated demo of the working prototype (https://youtu.be/xY7Q2rK5SBU)

[![UNDER.PLACE YouTube Demo Video](https://img.youtube.com/vi/xY7Q2rK5SBU/0.jpg)](https://www.youtube.com/watch?v=xY7Q2rK5SBU)

The live editor interface can be viewed at https://under.place, but is not very useful without being in context.

Please see the [Build Instructions](https://github.com/DECO3500-SandyDingoes/CreativeNarratives/blob/main/README.md#build-instructions) in the readme for how to build and deploy both the editor and installation software.

# Team Contributions Overview

**Adithya** 

- Coding prototype (first iteration of React based mobile interface)
- Research on similar design concepts
- Initial design and setup for first iteration webapp (including adding features for colours and fonts, user pin verification interface)
- Organising User testing sessions and finding participants

**Divya**

- Initial Research
- Site visit
- Storyboarding
- Ideation (Concept sketches, wireframing, Iterations through evaluation, prototyping)
- Usability testing - Focus group
- All promotional material design 
- Documentation (Design choices, Design Iterations, Design implication of research)

**Ee Thung**

- Documenting weekly tasks and information from meetings + studios
- Made evaluation survey(social) + conducting all evaluations
- Ideation on iterative improvements
- Documentation: ethical considerations, site observations, stand ups, evaluation and iterative design, linkage to frameworks, future work 
  - Research: Initial interview, research and writing on problem space, initial research into technical tools, design implications from academic papers, existing projects - social art + existing
- Promotional material: writing prompts, poster content, finalising design and structure
- Design process overview
- Formatting and migration of wiki content + images
- Jasper's rubber ducky :D 


**Jasper** 

- Teamwork facilitation (organising meetings, outlining goals, and documenting task allocations.) 
- Research design implications digital public art and location specific design.
- Multiple site visits and video capture for simulator.
- Hardware setup and configuration for evaluations and tradeshow.
- Implementation of installation software.
- Implementation of backend API.
- Re-implementation of editor web application.
- Configuration of relational database for post content, and key-value store for persistence of API key and connection codes.
- Repository readme, wiki content and formatting, design process overview.
- Tradeshow poster design iteration content.

**Mariana**  

- Cultural Probes
- User interviews
- Poster drafts 
- Evaluation survey 
- Sketches 
- UX design on Figma (font chose, wireframing)
- Survey on focus group
- Initial research  
- Future work - contextual

---

[AI Acknowledgement - AI tools were used for the first iteration of the editor prototype](AI-Acknowledgement)