This page is dedicated to the product biography that is linked to the STRVCT enrichment that Bas, Daniel and Robert are designing and developing.

This page will cover iterations, questions and feedback.


## Week 1
The first week was a bit strange for our project group. A lot of the concepts that come with STRVCT were very abstract to some people. Therefore a lot of deskresearch had to be done. And a lot of questions were asked.

Thanks to Laurens and Johnny we received some pretty neat answers that really helped us along the way.

### Question about WallScope and STRVCT
we had a few questions that we shared with WallScope in which they answered us:

* For what purposes do the structured vocabularies get used by the clients
* The API seems quite empty, is this supposed to be filled by ourselves just to make an app interactive or are we missing some parameters?
* Who is your target audience? If b2b is the focus, what kind of bussinesses is Wallscope helping/ looking for.
* Is the visualization for client meant to give them a full oversight of all data or is it more for in-depth detail view.
* We think it’s actually a good idea to see or atleast get an explanation what the current situation is.
* What would be an overall description of the user that will be using our front-end?
* Is there a focus on a frontend that only displays the data? Or do we add the CRUD functionality too?
* How do you spell strvct? Is it all uppercase, lowercase or only the first letter uppercase
* Is there a brand styleguide for wallscope products or for strvct? Is there a strvct logo?
* Can you show us a typical journey you and the client take with and without using strvct?

In which Johnny replied:

* Hey guys, I've tried answering all your questions here. Hopefully it helps! We're happy to arrange a time to call on Friday(tomorrow) if you feel you still need answers or want something clarified! Otherwise will speak to you Monday.
Let me know if you have any more questions or if I failed to answer something properly. You can always drop a message on Slack and I'll get back to you relatively quickly.

* For what purposes do the structured vocabularies get used by the clients
This can change on a case-by-case basis, but generally speaking a vocabulary is the only way we can ensure that tools we build for clients have any depth to them. We can use the vocabularies to index documents (done in a previous project), creating knowledge bases for our AI Models, as well as facilitating better lookup and information retrieval, among other things. The peacetech vocabulary you can see in the repo is a good example of a real-world use case. The clients literally handed us a word document with tab-indented words, and we turned it into a structured vocabulary that was then used to index a bank of real life ceasefire agreements, allowing clients to search through them effectively, and retrieve useful information about them. A lot of the times we use other ontologies to enrich their vocabularies, for instance the government here in the UK publish open linked data covering a range of topics, we tend to use geographical data quite a lot specifically. Here's some links:
https://standards.esd.org.uk/?
https://data.gov.uk/

* The API seems quite empty, is this supposed to be filled by ourselves just to make an app interactive or are we missing some parameters?
What do you mean by empty? Do you mean there is currently no vocabulary returned to you? We can always put a vocabulary in there for you to start off with. The current way this works is you would create a vocabulary from scratch or upload an existing one from the front-end you design, but if it helps you along to start with we can put a vocabulary in there for you. The idea is the client would be adding concepts to the vocabulary themselves through the app :) .

* Who is your target audience? If b2b is the focus, what kind of bussinesses is Wallscope helping/ looking for.
We're a b2b business. Wallscope has a lot of experience working with clients in the healthcare / humanitarian sector as of right now. However we are open to any client as long as the project will do some good in the world. We believe in empowering people by unlocking access to information and creating sustainable solutions which support change.

* Is the visualization for client meant to give them a full oversight of all data or is it more for in-depth detail view.
We're leaving this one up to you - as people who didnt' have any experience with structured vocabularies as of last week, we think you have a better idea of what would help the uninitiated understand what they're looking at. The current frame of mind I have on this is that they should be given a general oversight, but they can step down into details if they feel the need to. I am currently working on some sort of sunburst visualisation that would allow them to do so.
We think it’s actually a good idea to see or atleast get an explanation what the current situation is.
Sure, I can attach a few screenshots right now of what I have so far. I'd like to say it's a prototype and I do not want this to influence your design decisions too much. The visualisation is still a WIP.
If you'd like to see more I'm sure that can be arranged - can also host the frontend for you so you can upload terms to the API through ours instead of doing it yourselves to start with. Let us know.

* What would be an overall description of the user that will be using our front-end?
The user using the front-end will be a domain expert. This meaning that they will be extremely well experienced in their respective field, but will have little to no idea of what a structured vocabulary is, nor how to interact with. Previously, users have been healthcare workers, government officials, university lecturers, etc... They will be tech-literate but not linked data literate.

* Is there a focus on a frontend that only displays the data? Or do we add the CRUD functionality too?
The interface at the end will be a 2-in-1. We're still unsure as to how to visualise a vocabulary effectively, and that's why we've given you the prompt we did. The CRUD functionality we have in place as of now, while a work in progress, is something we're pretty happy with. However, if you find a decent visualisation and think you can tackle building a vocabulary through your app, we'd love to see what you come up with!

* How do you spell strvct? Is it all uppercase, lowercase or only the first letter uppercase
I named this bad boy myself and sometimes regret the name but here we are. STRVCT (pronounced /struct/) is all uppercase (officially, although I'm lazy so unoficially i type it all lowercase. I don't really mind, to be honest) and stands for "STRuctured Vocabulary Creation Tool". Not my best work but you try coming up with an acronym for this!

* Is there a brand styleguide for wallscope products or for strvct? Is there a strvct logo?
Currently no logo, really. Have been so focused on getting it working. Will surely have one eventually, but for now go wild. The current prototype build just has its name in stylised text I thought looked cool. We want you to design something you think is cool - I wouldn't worry about a style guide, we're open to anything! We do tend to use blues like in the screenshots below quite a bit

* Can you show us a typical journey you and the client take with and without using strvct?
When I first started working at Wallscope I had to sanitise the Peacetech data and turn it into a vocabulary. As far as I remember they originally sent us their terms in a format that meant we had no idea how they actually wanted anything structured. There was a lot of back and forth trying to explain to them how we needed their data shaped and what were going to do to it to make it machine readable. Eventually they sent a tab-indented file with terms structured in it. I then manually typed out each concept as RDF, by hand, validating as I went. This process took quite a while! (at the time, I was relatively new to the semantic world so there was also a lot of on the job learning ;) ). I have a suspicion there was a lot of confusion on the clients side as they waited to see why we wanted their data in a certain shape before we showed them the first build of peacetech.
Ideally, with STRVCT, a client will be asked to input their data directly into STRVCT for us, along the way the visualisation will update so that they can see and understand their vocabulary in a richer way. Once their vocabulary is complete, they can download it for their own uses, as well as provide us a copy (we're thinking we'll probably just grab their vocabulary from the triplestore ourselves when we get word they're done). The vocabulary can then be pipelined into a number of Wallscope processors to extract information, and we can build apps using this data for the client.
I hope that makes sense?


### Concepts
This week we will be focussing on parsing TTL data to Json(LD) and displaying the data with D3.

### Meeting with Coach
We attended several meetings with Laurens this week. We asked several questions about linked data and working together. Next to that we asked if it was fine to develop with NuxtJs or write vanilla JS. After discussing we as a team decided to write in vanilla JS and don't use frameworks. However we are allowed to use some libraries through the NPM system.

One very important subject was that we need to try to scope the problem of STRVCT towards one thing. As STRVCT comes with a visualization and a CRUD interface. Laurens advised to focus on the visual part first and add the CRUD interface afterwards. As both of the problems might become to complex and tech heavy for the time of 4-5 weeks.

During our meeting with WallScope we discussed this. And they also agreed, the main problem is visualizing the vocabularies. Thus we start prototyping!

### Code Review
#### Joost Faber
Robert had his Code Review with Joost Faber. He asked Joost some questions about how to start on a project with such an abstract goal. He mentioned to chop everything up into modules and divide these between the project members. Start by making a small bits of functionalities that will eventually add up to one and another.

### Design Review
#### Vasilis van Gemert
Robert had his Design Review with Vasilis van Gemert. He asked him how to approach this problem where the user might end up being overloaded with information. Vasilis was not that experienced with data visualizations therefore he said he did not have the right answer. However he advised us to contact Frank Kloos, Laurens Aarnoudse or Jan Jaap. Those three are experienced with data. Will continue...

## Week 2

### Code Review
#### Joost Faber
Today Robert had his code review with Joost Faber. He had a question about the fetch() function and how to implement such a function when working with data that needs dynamically rendered to multiple graphs when the user interacts with one of the graphs.

The solution was quite simple. Write code in a way by keep returning the results. When doing so, one has to write a function within the fetch .then chain that calls for a rendering function for instance. That way the data lives outside of the .then chain.

Also, Joost gave a suggestion of using GraphQL when working with massive datasets. We will take a look into that to make the data we are working on more readable and easier to work with.

#### Janno
Today Bas had his code review with Janno. They talked about project management and code quality. How do we make sure that we have a product that follows the same style and consistency throughout all the contributors.
We can manage to do so by prefixing the commits that we make. But we also need to make sure that we work in the same structure. That means that we need to work in the same repo. Work on issues and pull requests so we can see all the contributions and iterations that we make within the project.

Also speaking of code quality. All function should be descriptive on it's own. This enforces great code quality but it also makes sure that other contributors understand your code in a better way. Next to that, we will be doing ourselves a favor if we write down and follow specific code standards.

### Design Review
#### Koop Reynders
Today Robert had his Design Review discussed with Koop Reynders. They talked about the fact how you design a product that is not going to be overwhelming to the user. It is one of the problems WallScope comes across when they design products that contain a tremendous amount of linked data. The user ends up by not knowing what to do.

We discussed the combination of a zoomable sunburst chart with a treegraph and on top of the a breadcrumb path. We wanted to know wether or not this could be a good solution the the problem. The user will know where he or she came from and where the current selected datanode is within the dataset. Koop said that this would be a good solution and that it would also be something that needs some testing when the prototype is done.

#### Vasilis van Gemert
Today Bas had his design review with Vasilis van Gemert. They discussed the prototype that we had until that moment. How we display the linked data and how the interaction flow works within the product. Vasilis told us that we did a nice first attempt for the prototype.

He also mentioned to make sure to use your network and make use of experts that are familliar with linked data and visualizations. Laurens, our coach, could probably help us on that. Else Frank Kloos or Jan-Jaap are some other experts that we could ask for advice.

Next to that he told us that we should keep on experimenting with other similar explorers. Discover the pro's and con's of those explorers and combine them into a product that solves the problem of the big linked data structure.

## Week 3

### Meeting with coach
Today we had a meeting with our coach, Laurens. We showed Laurens our product and he was pleased with what he saw. Laurens understands the complexity and struggle that comes with working with D3 but he thinks that we made some nice progress to it.

We also discussed teamwork within the project. Overall we think that the teamwork has become better. Mainly because of Bas keep encouraging to work within the team repo and make issues for everything you work on. 

That way we encourage to keep on working and reviewing together. Thus maintaining overview and quality standards of the product.

Laurens advised us on working on an extra layer to the product. A layer that explains itself and how the user is going to be experiencing the product. The product is missing some points now that should be fixed: 

* Editing Triples
* Creating new Triples
* A guide on how to use the product (step by step tutorial?)
* Cool features that enhance the experience
* Live Search
* Crumble Path

### Meeting with Wallscope
Today we showed our product to WallScope (and WallScope showed their prototype to us)
We showed WallScope our prototype with the file structure graph and the sunburst chart. They really liked the idea of the product. They were also amazed by the fact that we made a product that was quite similar to their solution. Thus verifying that their solution is probably one of the few solutions that work best for this problem. Our product is different tho in a way that we visualize from an empty zero state to a starting node that is clicked on by the user. 

We opped some features, the same in the list above that we discussed with Laurens. They think it would be great to see them next week in the following meetup. 

We also took a look at the prototype WallScope had. It was a nice prototype to see and they had the functionality of editing, removing, adding triples. And they even had a live search to it.

We really liked their idea and we will continue to add the best from both worlds into our prototype.

### Code Review

#### Janno
Today Rob had his code review with Janno. We discussed code style and quality and also the complexity of the product versus the different rubrics that need to be filled.

Janno thinks it is best practice to work with one style of coding from the beginning of the project. As far as linting and working in modules, we got that covered. However when it comes to coding we think it is a good practice to have one standard. Thus Janno told us that it is important to refactor the code into one straight style and continue working with one style for the whole duration of the project.

Writing a piece about the rules we made up for coding and reflecting on our progress we made is something that is very valuable according to Janno.

Also Janno gave advice on the project. He thinks it would be a good decision to check what kind of features could be implemented to the application that really enrich the product. But also gives us ways to accomplish mandatory rubrics from the minor web dev.

Daniel discussed Browser-tech with Janno. How it would be a good practice to work with progressive enhancement within a complex D3 product in which we are working right now.

Janno advised us to experiment with a server side rendered table. On top of that we could add a visualization with css and javascript. And we could serve that back to the client side.

### Design Review
Today Rob had his Design Review with Koop. We discussed about how to create an User-Experience that enhances and explains the product in itself. However when Rob wanted to demonstrate the product. Koop immediately noticed that I had to explain several parts of the application:

* The user is now in the application itself, not at the start screen
* The user was already at the application screen because there was already a dataset available on the server.

For the following problems Koop had some hints for us in what way we should come with a solution to those problems. We need to come up with some kind of instruction/ zero state or whatever state that tells the user what is happening and what has happened and why a user sees a specific screen. 

In short: the application needs to be self explanatory.
This advice goes hand in hand with what Laurens advices us as well. We need to come up with a CMD like solution that really adds UX value to the product.

## Week 4 
After our meeting with the coach and WallScope we worked towards finalizing the end product. Before friday we wanted to add a few more features and complete the documentation for the project.

Some of the features were:

* Ability to add triples
* Add options to the product for a11y 
* Add styling to prototype
* Refactor login session
* Add Zero State
* Add multiple graphs

We ended up implementing all these features nicely. The last feature that we would like to add is elastic search. By adding elastic search we could segment even more of the big vocabularies.

### Meeting with Wallscope
Our final meeting with Wallscope went great. The people from Wallscope really liked our prototype and are looking into our code for sure. Some functionalities are a bit the same as what Wallscope already had. However they really liked the idea of having multiple visualisations and options to change for a11y. The lads from Wallscope offered us some help and they worked on the API while we were working towards the end presentation. The performance of the application is insane now. We are happy with the performance updates made by Wallscope.

We will be finalising the project with Wallscope upcoming friday by handing over the documentation and by answering a questionary send in by Wallscope

### End Presentation (Friday)
The big day. Today we showed our product to all our classmates that were following the minor web development. We saw a lot of products coming by from all kind of different sections. It was interesting to see that all these application were made in a few weeks. All kinds of diverse applications even.

Our application was received very well by the lecturers and coaches. And I think that we can be very proud of our product.


