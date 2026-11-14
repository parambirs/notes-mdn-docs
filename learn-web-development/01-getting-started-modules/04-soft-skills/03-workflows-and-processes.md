Workflows and processes
=======================

Typical technology combinations
-------------------------------

When building a website, you will use a combination of different technologies,
commonly referred to as a tech stack. At a very high level, a web application
tech stack might look something like this:

```
Front-end
HTML, CSS, JavaScript
|
Back-end
Node.js, .NET, PHP, Python, or some other server-side language
|
Database
MySQL, Postgres, MongoDB, or some other database
|
Web Server
Your own, built around a server product such as Apache, or a service like Netlify
```

On MDN, we are mainly concerned with the front-end part, but even that can be
broken down into lots of different pieces:
- You will probably use a JavaScript framework (such as React) to define the
  components that go together to create the user interface.
- The framework will probably use some kind of templating language (such as
  Mustache) to define the HTML structure but also provide functionality to
  dynamically include variable content.
- You will include information to style your content via CSS in a way that is
  compatible with the framework. This might be written in pure CSS, or a CSS
  framework (such as Tailwind) or preprocessor (such as Sass).
- A JavaScript project should include tests, to make sure that any new code 
  additions don't break its functionality. Tests are usually implemented using a
  testing framework (like Jest).
- Larger websites will use a packaging/build tool (such as Parcel) to improve
  performance by keeping file sizes down, removing unused components from the
  production code, etc.

Note: You will often hear websites and applications described as being built
using specific architectural patterns. For example, model-view-controller (MVC)
is a pattern that many JavaScript frameworks follow, while publish-subscribe 
(pub/sub) is commonly used by messaging applications. 

There will also be tools involved outside the actual tech stack itself to help
you manage it or create assets for the website, such as:
- Planning tools to help you plan what you are going to do throughout the course
  of the project at a high level (such as Miro).
- Version control systems (VCS). You will probably use a git-based VCS, such as
  GitHub.
- Graphics/interface design packages (such as Figma or Canva).
- Project management tools such as Trello or Asana.

Eventually, you will develop some knowledge of several of the above tools and
technologies, but you won't be an expert in them all, nor will you need to be —
that's what teams are for.


Job roles
---------

In a web development team, there are many different job roles involved:

__Product manager__

  Responsible for the whole website from a product perspective — how is the
  product performing in the market, compared to its competitor? What are its
  strengths and weaknesses? What new features is the target audience asking for,
  and which ones are the highest priority? What are the website's main success
  criteria, and how did recent new features help meet those criteria? The product
  manager will collect data and write reports to help the team understand how
  effective their work is, and prioritize future work.

__Project manager__

  Responsible for organizing the work the team needs to do. The project manager
  will create a project plan with prioritized tasks and due dates, assign
  personnel to do each task, hold regular check-in meetings to see if progress
  targets are being met and surface any problems, and adjust the plan as needed.

__User Experience (UX) designer__

  Responsible for understanding the needs of the product's target audience, and
  designing the product workflow/experience so that those audience needs are
  met effectively. Their work is often coupled with user research and testing to
  better understand the target audience, and creating wireframes to communicate
  ideas. The UX designer is one of the main consumers of the product manager's 
  reports.

__Graphic designer__

  Responsible for visual design work on the website project. Graphic designers
  are responsible for a variety of disciplines such as typography, choosing 
  color schemes, creating icons and other graphic assets, and creating website
  mockups based on the UX designer's wireframes.

__Front-end developer__

  Front-end developers use HTML, CSS, and JavaScript to create the visual part
  of the website that users interact with, bringing to life the behavioral and
  visual mockups created by the UX and graphic designers.

__Back-end developer__

  Responsible for the non-visual parts of the website. They write back-end code
  to request internal data, generate HTML pages from templates, and process
  external data submitted by users. They also handle web server configuration,
  keeping the site secure, etc.

__Full-stack developer__

  Handles both front-end development and back-end development tasks.

__Quality assurance (QA) engineer__

  Responsible for testing new features to make sure they work properly and 
  reporting bugs, communicating with the developers to help them prioritize
  the necessary fixes.

__Content specialist/technical writer__

  Responsible for making sure the textual content of the website works as well
  as it can for the target audience. This includes the structure of the 
  information and how it is navigated, the user interface text labels, blog
  posts, marketing text, and product documentation.


Work management processes
-------------------------

The project manager will use some kind of process to manage the website project,
monitoring progress on the different work items, making sure they get done in
the right order and on time, etc. The two main process types are:

__Waterfall__

  Refers to running a project in clear, fixed phases, where each one is 
  dependent on the previous one, and not too many changes in requirements are
  anticipated. Generally a single large result is delivered at the end of the
  project. Management of the team tends to be more bureaucratic, with less
  autonomy:
  - Waterfall projects tend to be better specified at the start and have less
    scope creep (adding requirements mid-project). In addition, larger, less
    frequent product releases are easier to handle in terms of release planning,
    marketing, delivering training and documentation, etc.
  - However, waterfall tends to be less flexible, and changes happen much more
    slowly. Waiting several months for a bug fix can be frustrating.

__Agile__

  Refers to running a project more flexibly, where multiple phases can progress
  simultaneously, and multiple smaller results tend to be delivered at various
  different milestones throughout the project. Changes in requirements are
  expected and can be handled by shifting priorities as required. Teams are
  generally more autonomous.
  - Agile projects are flexible and can adapt more easily to changes in 
    requirements. It can also be nice to have more frequent releases — bugs get
    fixed more quickly, innovation happens more often, and there is always
    something for the marketing team to talk about. 
  - However, there is more risk of scope creep and deadline slippage, projects
    often never feel truly finished, and there is more of a constant pace and
    pressure to deliver.

**Scrum and kanban**

There is a specific type of agile methodology called scrum, which has a fixed
set of rules about how a project is run. For example:
- The person in charge of the scrum is called the scrum master. This is quite
  often just the project manager with a different name.
- The work to do is divided into cycles, called sprints, which are typically
  two weeks long.
- Before each sprint, potential new work items are discussed, and if accepted
  into the sprint, they are put into a backlog.
- Work items are taken from the backlog and move through different phases
  towards completion, such as "in progress" and "in review".
- The scrum master holds short daily stand-up meetings where everyone talks 
  about the progress they've made and any issues they might be having, so
  problems can be caught early.
- At end of each sprint, the scrum master holds a retrospective meeting to 
  review what went well, what didn't go so well, and what lessons can be learned
  before the next sprint.

Another type of agile methodology is called kanban, which has fewer rules than
scrum, doesn't use sprints, and tends to focus more on the continuous 
improvement aspects of agile. Kanban is particularly useful for managing
continuous processes that don't have a clear defined end, such as customer
support tickets.

Tools such as Trello and Asana provide visualizations that show the status of
different work items in a project. They are usually called Kanban boards, 
although they can be used to manage different process types, not just kanban.
Kanban boards consist of different columns, which can represent different work
statuses in a scrum project ("backlog", "todo", "in progress", etc.), different
types of work ("research", "design", "development", etc.) or whatever else is
useful for your project.

GitHub projects provide another good tooling option, and are free to use.


Getting practice with project workflows
---------------------------------------

You should read up on the above processes, and practice tracking some of your
work or personal projects using a kanban board. Even if you're doing something
solo, it can be great to practice the workflow of:
1. Creating tasks.
2. Deciding how big they are or how long they will take.
3. Prioritizing tasks.
4. Putting them in order with due dates.
5. Starting to work on different tasks.
6. Setting their statuses ("in progress", "blocked", "done", etc.) as the work
   progresses.

Track the progress of a complete project from start to finish — try it with your
own website or a side project of some kind. Also, try contributing to an open
source project or two; many of them will use a process to track their work
similar to what we have described above.




