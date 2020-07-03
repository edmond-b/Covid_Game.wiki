[Live Game](https://laughing-brattain-9a3cce.netlify.app/)

[GitHub Page](https://github.com/edmond-b/Covid_Game)

[Wiki Home](https://github.com/edmond-b/Covid_Game/wiki)

**Approximately a minute and a half each.**

**Don't get too technical, keep it plain English.**

**Mention specific situations that occurred** ()  


Talking points:
***

**1. Intro -** What is the project (Maybe mention how it started as an informative game for kids and how it shifted towards satire). 

   **a) Tech Stack -** What we used to make this project (Node, React, Vanilla JavaScript, Jest, Travis, Netlify) and why. ().  

   > Links: [GitHub Page](https://github.com/edmond-b/Covid_Game)

   > [Tech Stack](https://github.com/edmond-b/Covid_Game/wiki/Technical-framework:)

```
Hello. We are The Great Supine Protoplasmic Invertebrate Jellies.
For our final project we decided to do a game related to the current covid situation. Initialy 
the plan was to do an informative game for children to learn the guidlines around covid. 
However we couldn't help ourselves, and as the days went on it started leaning more towards 
a satire piece.

The game could be described as a Super Mario clone, but better.

For the project we used Javascript, Node and React for our tech stack. Jest for testing. 
Netlify for deployment and travis CI for continous intergration.
You can have a go at the game yourself by following the link at the botom of the page. 
Everything we will be talking about in this presentation has been documented in our
wonderfully organized project wiki, which can be found on the about us page on the site.

Lizzie will now talk to you about how we did the planning and managing for the project.  


```
* Planning 
Prior to this project, none of us had any experience of coding a game. Therefore, we felt that using an agile working environment was vital to ensure we structured our time well. This meant that the team kept to a routine of morning stand-ups to discuss our daily objectives, pair programming throughout the day, and 5pm retros where we would share knowledge and reflect on our work. 

Trello was a highly useful tool that enabled us to break down the project into manageable segments. As our code-streams would often interlink, this facilitated a far more organised way of separating the workload and helped monitor our productivity, along with other metrics.

Planning the project itself helped us envision the game, hone in on a narrative, and also give us more confidence as to where to begin. Mock-ups and domain modelling were just some of the many diagrams we made.  I will now pass you to Gareth, who will discuss the internal MCV infrastructure of the game. 

```
 
```

**1. Planning -** Planning and modelling we did (Agile work flow, Trello). 

   > Links: [MVP](https://github.com/edmond-b/Covid_Game/wiki/MVP), [Trello](https://trello.com/b/xqCHwVRK/gaming-finalproject), [Mock Ups](https://github.com/edmond-b/Covid_Game/wiki/Mock-Up), [Domain Model](https://github.com/edmond-b/Covid_Game/wiki/%22Domain-Model%22), [MVC](https://github.com/edmond-b/Covid_Game/wiki/Design-Pattern---MVC)

```
# MVC
*  We used MVC for our design pattern. This is to separate the responsibilities of our game in a clear - organised way.  


## View
* Add objects to the stage that the player can see, this is handled by the index and game files  

## Controller
* Handles collision and key presses 
* If the up key is pressed this tells the controller to tell Boris to jump
* If the controller detects that Boris has collided with a platform, Boris will stop falling

##  Model
* All elements seen on screen are separated into their own models.
* Each model has a list of attributes that determine their behaviour  
* For example Boris has a speed attribute to determine how fast he moves 
* Platforms have size and position attributes to determine how they are placed on the screen
* These attributes get changed depending on the controller action (As mentioned previously)

I’ll now pass you over to Jo who will present a small demo. 
```

**2. Recorded Demo -** Some talk about the features of the game as the video plays in the background (Move, Jump, Die, Score, Infection Rate, Collisions).

   > Links: Video Link Here!
   
   > Live Game [Here](https://laughing-brattain-9a3cce.netlify.app/)



JO Script: 
```
Home page 
This our website for Run Boris, Run

We have a home page where you can see the inspiration for the game and give the player a taste of the retro, pixel game
	
Rules page explaining the keys and rules 
	This is a simple clone of super mario with a social distancing twist 

Small about us 

Play 
- Movement left and right and jump 
- When jumping soundbite of Boris 
- Can mute and unmute 
- Pause and unpause 
- Randomly spawning sprite 
- Randomly spawning platforms and pit falls 

- When the character is hit by a passerby the infection rating increase and a Boris soundbite is played

- with logic to ensure you cab always cross a pit via floating platforms 
- Notice the the passerby have increased in speed and multiple - this indicates a new level 
- Detection Collision for the platform 
- Collision for pit falls - when you fall in you are quarantined and game is over 

- Now lets look at the other way to lose the game 
- if your infection rate reaches 1, as per gov guidelines you are now quarantined 
```

**3. Animation -** Here we can quickly talk about how sprites work and the challenges of getting them to work (Getting frames to loop). 

   > Links: [Animation](https://github.com/edmond-b/Covid_Game/wiki/Coordinates-and-Collision)

**4. Sound -** Here will be similar to animation but for sound (How are sounds triggered).     

   > Links: N/A

```
"We initially started the project looking to use JavaScript in conjunction with the Phaser game frame work…. We felt that this would enable us to deliver a high-quality game very quickly. One of the requirements for the project though …and a cornerstone of the curriculum here at Makers.... was that we needed to be able to Test Drive the Development of our code or rather write tests that would justify every line of code we wrote before actually writing a line of code… 

By the end of day 1 it had become quite apparent that TDD wasn’t really done for games at all, and by the end of day 2…. despite Phasers clear strengths….. the lack of documentation around the frame work (in particular testing), meant that it was very unlikely we’d be able to write satisfactory tests and produce a game at the same time…. (or indeed at all) 

For this reason, we had to stop working with Phaser and start writing our game again... this time using 1st principle and JavaScript alone… 

The reality is that it wasn’t actually possible for us to write the game, implement our own collision detection + physics…. and TDD everything before doing so…. but… the wealth of standards based api’s and documentation available for JavaScript and HTML5 enabled us to start breaking the problem down into clearly definable chunks.

One area that gave us some concern was audio…

These concerns were short-lived though... and once we got going, we found it very straight forward to utilise the HTMLAudioElement API already built into HTML5.  This enabled us to build on the light hearted nature of the game, take a traditional approach to the in-game music and bring our character to life through the use of topical soundbites as you’ve already heard!

Using this standards-based approach enabled us to build on our learning + TDD our SFX class in its entirety… keep our code base dry whilst triggering, muting, pausing and manipulating.... the in-game audio elements… whilst remaining faithful to the MVC model already describe by Gareth..."

So… our project had a number of challenges... but once we started to overcome these, we started to pick up pace and build on our achievements..a subject that Hibo is able to talk more about now...! 

```

   > Here's a Game [Link](https://github.com/edmond-b/Covid_Game)

**5. Testing -** Challenges of testing a game (Integration tests we're very difficult/not possible, why Phaser can't be tested).  

   > Links: N/A

   > Here's a Game [Link](https://github.com/edmond-b/Covid_Game)

**6. Learning Journey -** Bit of a summary (How we worked as a team. Stand ups, Retros).  

   > Links: [Retros](https://github.com/edmond-b/Covid_Game/wiki/Retro-Home)

**7. What went well**
```
Thanks Colin, I’ll end our presentation on a positive note by talking about what we feel went well. And firstly we feel our biggest accomplishment was coding the complex game logic like animation and collision detection ourselves from scratch. It was definitely a steep learning curve to begin with but we got there and we’re really proud of what we accomplished. 

And secondly, we learnt not to be precious about code - you can always delete it and start again and that’s absolutely fine! 

Having clear responsibilities that were shared across the group was something we feel we did well and it meant that everyone felt they had contributed to the project 

Finally, good morale. We came across quite a few challenges but we kept each other in high spirits and had a lot of fun. 


Thank you for listening and you can use the link on screen to play for yourself. 
```

_**La End**_