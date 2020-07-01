This part of the wiki covers almost all my learnings during the complete Meesterproef session.

# First Part
I want to start with a disclaimer at first. When we started working with WallScope we had our meeting pretty soon. However the concept that WallScope had to share with us was pretty 'magic' to us. We did not quite understand what WallScope was aiming for. So WallScope gave us some documents which we could read to get our hands on what they are working with. And what they want to offer to their clients.

At first we thought that WallScope wants to make a system in where their clients can 'dump' datafiles. And the system would create linked data from that in a triple store way. However after a week or two we came to the conclusion that this was not quite what WallScope had in mind.

WallScope wanted to create an interface that can display data in a way that it makes sense to the user. When working with data that is very big you come to a problem that visualizing everything in a bunch becomes quite difficult.

So me and the rest started working individually on some concepts. We did not quite know if we wanted to work together or solo. So everyone worked on their own project and we shared some ideas.

After a few concepts, brainstorm sessions, coaching moments with Laurens and pitches with WallScope. We came to the conclusion that it would be best for everybody to work together.


## Vue JS
Since the start of working with the Ember Framework during the Information Design track I was interested in working with the Vue JS framework. I started with a standard Vue JS application with Nuxt added to it. I made a portfolio website once in vue but it was more a templating engine with a router to me than a web application.

## Nuxt JS
Bas advised me to give Nuxt a try. As Nuxt will make the complete environment from Vue even better and you could start prototyping right away. I really likes Nuxt. The way it watches file changes and creation/deletions being made by the developer. I started on working with a standard SPA environment and read a lot about the WallScope STRVCT project. However due to grading issues and learning processes we choose to keep it vanilla in the second part of the meesterproef.

So I continued with Nuxt and made my Weekly Nerd project instead with Nuxt. You can find it here: [Weekly Nerd](https://robert-hoekstra.github.io/weekly-nerd-1920/)

# Second Part

The second part of the project contained the last 3 weeks of the project. We told our coach and WallScope that we would work together. And that we would share and create the best of both worlds when it came tot the different concepts that we made.

We made sure that everybody had a role within the group. Bas being the project manager and setting up everything that is related to working with GitHub projects and version control. Daniel and I were more focussed on designing an interface and creating it with the help of frontend techniques like D3 and the STRVCT API.

From this moment till the end of the project we started working as a group.


## D3
We al agreed upon the usage of D3 to visualize the data that we retrieved from the STRVCT API.
D3 is a JavaScript Library I first used during the Information Design Track. It is a very big, complex and strong library. D3 was very intimidating for my during the Information Design Track. However I knew the potential of D3 and together with Daniel we worked on getting some visualizations done. Starting with the Sunburst Chart.

We noticed some other libraries that could also be used to display the data however most of them lack the variety D3 offers to developers.

### Sunburst Chart
So to begin with we started working on a Sunburst Chart. The first week and a half we tried on getting the chart done. This included making sure the data was in the right structure (which it wasn't). But also making the right calculations to display the data in a way that it would make sense to the user.

We started tearing down examples we found on the showcase page of D3. And after a while of trial and error we came to our core problem, why our data would not visualize.

In order to display linked data in a sunburst one have to make sure you enter a JSONLD file to the chart. And it is also important to add a value of 1 or 2 to every single last child element in the hierarchy. The code that we found calculates the sized of every parent based on the amount of children it is (and thus adds up all the values that are stored within the child elements). By doing so D3 knows at what layer a child is being positioned in the chart. But also knows how big the partition within the circle needs to be allocated to the child element.

At first we had a very big sunburst chart that visualized all the data. We instantly knew that this wouldn't be the right solution for WallScope.

So I started on thinking in ways that we could improve and enhance the user experience if it comes to the sunburst chart.

One of the very first improvements that I worked on was making sure that the user could zoom & pan on the sunburst. This way the user can navigate and read the data in his own way. Adding this functionality was quite a problem. Eventually I came with an solution to add the viewBox property to the SVG sunburst chart. and on top of that a div that is smaller than the SVG with some overflow properties. This made sure it was possible to scroll and pan. This did not quite work as planned. So eventually I stumbled upon D3.Zoom(), a sub library that I came across first but I didn't quite figure out how to use it. As the viewbox solution did not work completely well I wanted to add D3.Zoom to the chart as wel. I added the D3.Zoom() function on the group being made within D3. In this way zooming is working great, however I did not manage to fix the panning issue. When a user tries to pan the chart bounces to a different universe within a split second which brakes the chart.

I also came with the idea to segment the data that we visualize into chunks that were relevant to the user. This could be achieved by adding a live search, or in our case: A filetree structure in which the user selects a starting node that acts as the parent for the sunburst chart. 

The user now has the ability to navigate through the information via the sunburst and the filetree structure. Thus making it a better user experience in my opinion. I think it is very important to let the user learn what he sees and how to use the program bit by bit. You won't achieve that goal by visualizing all the data at once.

So I came with the idea to add a zero state to the chart. A zero state that explains the user with text to select a starting node from the list on the left sidebar in order to visualize the linked data.

## Linked Data
The lads from WallScope provided us with an API in which we could make calls to. The api would answer the request with a list of JSON objects. It was our task to make sure the JSON data gets transformed into JSON-LD data. Nested JSON data that can be used to display information with D3 visuals.

Daniel started working on cleaning the data and made his own vanilla ways of creating the desired data structure.

I started to fiddle with D3. Because I know it should be possible to manage these large amounts of data with D3.

### D3.Nest
I ended up using D3 nest with rollup and sum methods to create the desired Data I needed. Unfortunately this piece of code did not make the end product as Daniel simply fixed the linked data issue a few moments earlier than I did. However I did figure out how to create JSON LD with D3 and I am very happy with having that piece of knowledge.

### Concept of Linked Data
I learned a lot from Linked Data. More than I knew from Information Design. However writing it all down in this wiki would be repetitive as I have documented our and my findings here in the group repo: [My understanding of Linked Data](https://github.com/aaraar/strvct/wiki/Design-Rationale#what-is-linked-data)

In above link I discuss the structure, syntax and usage of linked data.

## GitHub
As mentioned before, Bas took on the role of project management. And thus we all agreed on working in a specific workflow. This workflow seemed pretty interesting to me but also frightening at the same time. At first I did not really felt comfortable with committing and making pull requests. As I rather just shared my code during live sessions or via slack. However for the minor web dev I really wanted to know how it is work within a group on a project via GitHub

More of my progress with GitHub and working in a group can be read below:

### Projects
Over the last couple of months/years I did quite some tech projects together with other students. However I never really dived into working together on a project in GitHub. Normally we would just have 1 person owning a repository and making sure it would be online and working by the end of the course. However this time Bas had a setup a very neat environment to work with. Everything was completely linked to GitHub, automatically checked by Lighthouse CLI and deployed to Heroku.


We discussed some rules that would improve our workflow. Rules about branches, committing, reviewing and merging.

### Branches
For every feature that we would work on we would work from a newly created branch from the develop branch. This way we could easily maintain overhead and hopefully don't get a lot of merge conflicts in the feature. This went really well as all members worked on their own branches.

### Commits
For every new feature on its own and every small sub feature we agreed to commit every time when a feature was done. The commit needs to be described in a way with a message that it is easy for others to follow what the commit is all about.

### Pull Request
After a feature was worked out we made sure to fire a pull request. The pull request needs to be labeled and added to the GitHub Project. In order to accept the pull request, a review from all members was mandatory. We did so in order to maintain code quality but also to make sure that we had 3 people looking at the same code every time. We think that this would make the chance of having errors as small as possible.

When the reviews were positive and the pull request was accepted as 'ready to merge' by the other members. The feature would be ready to be merged into the develop branch.

### Review
Reviewing is something we did together and solo. Many moments during the project we worked on a single feature via Discord livestreaming. The also explains the amount of commits and pull requests variating from member to member. On the other hand we did some solo reviewing as well. Personally I really liked the live coding as I could learn very much from Bas his coding. But it was in my opinion also a very great way to discuss the project and to be up to date with the project.

### Merging
Merging actually went as a charm. I heard a lot of horror stories about merging. But this approach Bas thought us the last couple of weeks made sure that we had less to zero merge conflicts!

## Live Sessions
During the second phase we worked together a lot on Discord. Sometimes we worked solo on a feature to combine it as a whole (A11Y settings, Filetree, Upload of Data, styling, layout) but sometimes we also worked together on solving a problem within a feature that would take up a lot of time. For instance, cleaning the data. Or visualizing all the graphs in a way that it would make sense to the user. I personally learned a lot from Bas his github workflow and coding, he is much more experienced than I am so that was a great learning chance to see how he codes. Together with Daniel I had a lot of coding and concepting sessions that formed the prototype as it is right now.

## Documenting
As far as documenting goes. I took the role of making sure to document everything that would be needed in order to create a professional document to the repository we were working in.

Most of the wiki, including the Design Rationale has been written by me [Design Rationale](https://github.com/aaraar/strvct/wiki/Design-Rationale).

Documentation was a big part of the meesterproef and together with input from Bas, Daniel and Me we managed to create documentation that is really valuable to us and others.


