
# DevOps

## Intro Culture

DevOps is the union of people, processes and products to enable continuous delivery of value to our end users.

### Continuous Planning

**Waterfall Methodology**: Classic outdated SDLC methodology. 

- Being linear and sequential, it emphasizes on the need for a logical progression of the phases involved.
- Static Planning
- One phase must be carried out to completion then its output used as the input for the next

Business plans are constantly disrupted by changes in the market with companies now needed to course correct weekly even hourly. 

**Continuous Planning**: continuous and holistic translation of an organization’s strategy into planning objects that form the prioritized workload for the DevOps teams in order to realize the stated improvement goals to increase outcome

Continuous Planning Tree

- **Product vision**: Yearly review: High-level vision with users, business goals & success metrics ← Executive team
    - **Roadmap**: Quarterly review: Long-term plan, ~12months out
        - **Release**: Monthly Review: Mid-term plan, ~2to 3 months out
            - **Sprint**: Bi-weekly review: Short-term plan, ~1 to3 weeks out
                - Stories: Daily review: Specific user need, ~1to 3 days              ← Engineering team

**Static vs. Continuous Planning**

- **Static (Waterfall)**:
    - Fixed requirements
    - Time variable
    - Variable resource
- Continuous / dynamic(Agile):
    - Variable requirements
    - Fixed time
    - Fixed resources

**Agile Methodology:** umbrella term for several iterative and incremental software development methodologies

- **Mindset:**
    - Agile does not mean that there won’t be problems
    - You may need to revisit requirements / implementations – this is a good thing
    - Agile is empirical
    - Agile is not good at guaranteeing a certain piece of functionality at a certain point in time
    - Agile requires discipline and sometimes tough decisions (prioritization)
- **Values (4):**
    - **Individuals and interactions over processes and tools**
        - Strong collaborating team > processes and tools
        - Coherent team > individual gurus
        - Put more effort in building coherent team
    - **Working software over comprehensive documentation**
        - Too much documentation is costly and documents become outdated
        - Generate just enough high-level structure/dynamics documents
    - **Customer collaboration over contract negotiation**
        - Continuous customer feedback is essential
        - Customers work closely with team
        - Feedback derives future iteration
    - Respond to change over following a plan
        - Plans must be flexible to change
        - Changes can and will happen
        - Multi-level planning: Weekly meeting → Iteration plan → overall plan
- **Principles (12) (Agile Manifesto):**
    - The highest priority is to satisfy the customer through early and continuous delivery of valuable software.
    - The project team welcomes changing requirements, even late in development. Agile processes harness change for the customer’s competitive advantage.
    - Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale
    - Business’ people and developers must work together daily throughout the project.
    - The process builds projects around motivated individuals, giving them the environment and support they need, and trusts them to get the job done.
    - A face-to-face conversation is the most efficient and effective method of conveying information to and within a development team.
    - Working software is the most important measure of progress.
    - Agile processes promote sustainable development. The sponsors, developers, and users should maintain a constant pace indefinitely.
    - Pay continuous attention to technical excellence, and good design enhances agility.
    - Simplicity is essential. This is the art of maximizing the amount of work not done.
    - Self-organizing teams produce the best architectures, requirements, and designs.
    - At regular intervals, the team reflects on how to become more effective and adjusts its behavior accordingly.
- **Practices & Frameworks (method):** all fundamentally incorporate iteration and the continuous feedback that it provides to successively refine and deliver a software system
    - **Iterative**: iterate the idea and improve as we iterate over versions. When you move from one version to another, you decide (based on feedback) what you need in the new version as a better choice and what you need to discard.
        - eg: Skateboard → Scooter → Bike → Motorcycle → Care
        - Full specifications of requirements are usually not known.
        - he small part of the system developed is reviewed to identify further requirements.
        - Every successful iteration produces a software build upon which more features are implemented.
        - Advantages:
            - Quick software turnaround enables the customer to give feedback from interacting with it
            - Suitable for projects with changing requirements or those not clear from the onset
            - Since the software is built in the early stages of the system development, it is easy to detect and fix problems
            - Open to valuable customer feedback
        - Disadvantages:
            - There might be design issues cropping up in the future since not all requirements were taken into account initially.
            - New features being implemented may make the users request for more. The project may thus take longer than expected
            - Continuous and necessary customer involvement may be a burden to the client
            - Not suitable for small projects
    - **Scrum**: agile framework that allows us to focus on delivering the highest business value in the shortest time
        - The business sets the priorities. Teams self-organize to determine the best way to deliver the highest priority features.
        - It allows us to rapidly and repeatedly inspect and evolve actual working software (every two weeks to one month).
        - Every two weeks to a month anyone can see real working software and decide to release it as is or continue to enhance it for another sprint.
        - Driven by daily and ‘monthly’ feedback loops.
        - Wraps existing engineering practices
        - Risk management: supports management of risks upfront and exposes them throughout the effort
        - Roles:
            - Product Owner: Business /Customer Advocate
                - Represents and Manages stakeholder interests
                - Owns Backlog
                - Establishes, nurtures and communicates product vision
            - Scrum Master: Maintains a healthy team – Serves, Leads Facilitates
                - Manages Scum Process (Daily scrum etc)
                - Clears blocking issues
                - Agile Coach
            - Team: Executes on the Vision andProduct Backlog
                - Self managing / organizing
            - Customers / Stakeholder: Personor group that has positive or negativeinterests in the project
                - work with the Product Owners toprioritize the Product Backlog
                - Provide Vision
                - Pay the bills
        - Ceremonies:
            - Sprint Planning: Team pulls a small chunk from the top of that wish list
            - Sprint Review/Retrospective: Sprint ending recap. Work should be potentially shippable
            - Daily Scrum/stand up: Meet each day to assess progress (15 mins)
                - What you did yesterday | What you will do today | Any Blockers
                - Not for problem solving
                - Helps avoid other unnecessary meetings
                - Backlog Refinement: Add new work, Remove irrelevent items, Prioritize
        - Artifacts:
            - Product Backlog: Prioritization Wishlist created during sprint planning
                - Epic: Highest level, user centric, cross spanning
                - Feature: System-centric grouping, what a system does
                - User story: Value-centric piece of work that should contribute to the overall value of the product
                    - INVEST: Independent, Negotiable, Valuable, Estimable, Small, and Testable
                    - Acceptance Criteria: conditions that a product increment must satisfy to be accepted by a user, customer, or in the case of system level functionality
                    - Done: set of agreements decided by the team that describes when a work item may be closed on top of AcceptanceCriteria.
                - Task: Specific actionable task
            - Sprint Backlog: chunk from the top of that wish list planned for the the time sprint
            - Burndown Charts: graphical representation of work left to do versus time
    - KANBAN: Demand controlled system where replenishment happened based on market conditions
        - Based on a pull system, rather than a push system
        - Components:
            - Story Card Board: represents the state at any point in time
                - Tries to limit the amount of work at any stage
                - Aims at minimizing waste states and identifying bottlenecks
        - Advantages:
            - It helps in visualizing the system and exposing problems
            - It allows us to evaluate the impact of process changes
        - Measurements:
            - Lead time - time taken from request of item to its completion
            - Cycle time – time taken to finish the task
            - Throughput – Amount of work delivered in a timeframe
        - Difference between scrum:
            - Kanban doesn't prescribe roles
            - Kanban limits work with the WIP limit per stage, not by time
            - Both methodologies can be combines (Scrumban)

## Lean Product Management

**Product-centric model Benefits**:

- Speed to market
- Agility when faced with change
- The move to digital business
- Customer Satisfaction
- Ability to reorient quickly
- Knowledge retention

Lean product-centric model: Opportunity → Ideas → OKRs → Discovery → Validated backlog → Delivery → Value

For **OKRs to be helpful**

- Empowered Product teams, NOT Feature Teams
- Active leaders NOT passive Leaders
- Product Teams objectives NOT Managers objectives

**Dual Agile Track:**

- PM, Designer, Engineers → Objectives → Discovery → Stakeholders
- Engineer, SRE/Ops, Designer PM → Delivery → End users

**Product discovery:**

- Value: Will customers buy this, or choose to use it?; PM and PO
- Viability: Does it work for our business?; PM and Marketing
- Feasibility: Can engineering Build this?; Engineers
- Usability: Will customer/ user figure our how to use it?; UX

Product: Marketing: Focuses on what customers actually buy

Product Manager: Focuses on why a feature matters

UX Designer: Focuses on what a feature is & why it matters

Engineer: Focuses on how to build and deploy the features

### Product Management

Product: anything that delivers an ongoing business capability.

Product manager: CEO of the product

Lean Product Developments: process for building products faster with less waste (MVPs)

- All teams in lean organizations work on the product from beginning to end.

Aligned autonomy: establish the vision and mission that are driving the transformation journey

- Vision: focuses on the future; it is a source of inspiration and motivation
    - Not a list of features bug fixes or technical debt
- Mission: concentrates on the present; it defines the process; critical processes and it informs you about the desired level of performance
- Strategy: provides the initial context for creation of OKRs
- Key Results (OKRs): strategic goals set by Leadership with the activities software development teams perform on a day-to-day basic
    - Objective is the direction
    - Key result is the measurable output

Product owner: sole person responsible for managing the product backlog

- responsible for maximizing the value of the product
- Needs:
    - Organizational Knowledge: Understanding how your company really works
    - Product Knowledge: Knowing the ins and outs of your products
    - Industry Knowledge: Deep understanding of customer problems

Product manager vs Product owner:

![Screenshot 2023-12-17 at 3.14.35 PM.png](Session%2028%20Review%20for%20final%20exam%201ebaf70462004261b884db64c1ac10fb/Screenshot_2023-12-17_at_3.14.35_PM.png)

### Continuous Collaboration

Five dysfunctions of a Team

1. Absence of trust
2. Fear of conflict
3. Lack of Commitment
4. Avoidance of Accountability
5. Inattention to results

Conway’s Law: for a software module to function, multiple authors must communicate frequently with each other. Therefore, the software interface structure of a system will reflect the social boundaries of the organization(s) that produced it

**Continuous collaborations**: Ability to work together across technical and cultural boundaries as a unified team to accomplish a goal through practices like ChatOps and technologies likeMicrosoft Teams or Slack

- Applied Manifesto Principles:
    - The most efficient and effective method of conveying information to and within a development team is face-to-face conversation
    - At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly.
- Alignment: The big picture in light of our business goals and directions
- Autonomy: The detail about what we’ll deliver to achieve our business goals

Wiki: A repository tool to share information, create public projects, Do versioning to collaborate with team members and stakeholders

## DevOps Architecture

**Software Architecture**: about making fundamental structural choices which are costly to change once implemented.

**Agile Architecture**: supports Agile development practices through collaboration, emergent design, intentional architecture, and design simplicity.

**Evolutionary Architecture**: supports guided, incremental change across multiple dimensions.

- Incremental Change: describes two aspects of software architecture: how teams build software incrementally and how they deploy it.
- Guided Change: once architects have chosen important characteristics, they want to guide changes to the architecture to protect those characteristics

**Appropriate coupling**: identify which dimensions of the architecture should be coupled to provide maximum benefit with minimal overhead and cost.

- **Characteristics**:
    - Multitude of stakeholders
    - Separation of concerns
    - Quality-driven attributes
    - Conceptual integrity
    - Cognitive constraints
    - Recurring styles
- Styles: Specialization element
    - General eg. Layers, pipes and filters
    - Distributed systems eg. client/server, three-tiers, broker
    - Interactive systems eg. Model-viewController, Presentation-Abstraction-control
    - Adaptable systems eg. microkernel, reflection
- Achritechture Dimensions
    - Information
        - Schemas and Structure
        - Labelling systems
        - Navigation system
        - Search System
    - Data
        - Online transaction processing (OLTP)
        - Online Analytical processing
        - ETL
        - Big data
        - Reporting Dashboard
        - Format preserving encryption
    - Operational
        - Immutable Infrastructure
        - Container Management
        - Services Versioning
        - Shift-right testing
        - Secure Ops monitoring
        - Blue-green & deployment
    - Security
        - App Security
        - Identity and Access
        - Endpoint Security
        - Secure operations
        - Infrastructure Security
        - Data Security
    - Application
        - Event Driven
        - Microservives
        - 3-tier
        - SOA
        - Cloud-native
        - Serverless
    
    ### **Software & Cloud Architecture Patterns**
    
    Design Patterns: styles can be viewed as patterns describing the high-level organization of software, other design patterns can be used to describe details at a lower level.
    
    - Low level design patterns
        - Creational Patterns (eg. Builder, factory, prototype, singleton)
        - Structural Patterns (eg. adapter, bridge, composite, decorator, façade)
        - Behavioral patterns (eg. Command, interpreter, iterator, mediator)
    
    Architecture design decisions: fundamental decisions that profoundly affect the software and the development process
    
    **Software Architecture**: taking the characteristics of the software and converting it into a structured solution that fulfills your business needs and technical requirements.
    
    - **Monolith**: All functionality located in the same component.
        - Bad scalability
        - Very Simple
    - **Layered Pattern**: used to structure programs that can be decomposed into groups of subtasks
        - eg: Presentation → application → Business Logic → Persistence → Data
        - Advantages:
            - Layers make standardization easier as developers can clearly define different layers
            - Each layer can focus solely on its role. This makes it maintainable, testable, easy to assign separate roles, and easy to update layers separately
        - Disadvantages:
            - Not universally applicable to all software solutions
            - ends to lead to a monolithic application that is hard to split up afterward
    - **Client-server**: two parties; a server and multiple clients. The server component will provide services to multiple client components. Clients request services from the server and the server provides relevant services to those clients.
        - Advantages:
            - Centralization: easy to manage as you find the information in one place
            - Adaptability: it is generally possible to scale your server side.
        - Disadvantages:
            - centralized server is a single point of failure for all clients
            - Server performance bottleneck -> scalability design required
    - **Master-Slave Pattern**: two parties; master and slaves. The master component distributes the work among identical slave components, and computes a final result from the results which the slaves return.
        - Advantages:
            - Simple communication pattern
            - Easy to scale from the slave side
        - Disadvantages:
            - The slaves are isolated, meaning that there is no shared state between them which can increase overhead
            - The latency in the master-slave communication can be an issue in real-time systems
    - **Broker Pattern**: used to structure distributed systems with decoupled components. These components can interact with each other by remote service invocations.
        - Advantages:
            - Allow dynamic change, addition, deletion, and relocation of objects
            - Makes the distribution of objects transparent to the developer
        - Disadvantages:
            - Requires standardization of service descriptions and broker management
            - Lower fault tolerance of server fails or broker fails
    - **Event Bus Pattern:** primarily deals with events and has 4 major components; event source, event listener, channel and event bus. Sources publish messages to particular channels on an event bus. Listeners subscribe to particular channels. Listeners are notified of messages that are published to a channel to which they have subscribed before.
        - Advantages:
            - New publishers, subscribers and connections can be added to the product easily
            - Effective for highly distributed applications
        - Disadvantages:
            - Scalability can be a problem as all messages travel through the same event bus
            - Testing the interdependent components is an elaborate process
    - **Peer-to Peer**: individual components are known as peers. Peers may function both as a client, requesting services from other peers, and as a server, providing services to other peers. A peer may act as a client or as a server or as both, and it can change its role dynamically with time.
        - Advantages:
            - Supports decentralized computing
            - Highly scalable regarding resources and computing power
        - Disadvantages:
            - Security is difficult to guarantee
            - Performance depends on the number of peers used
    - **Model-view-controller pattern**: divides an interactive application in to 3parts as, model - constaints the data structure, View - Displays info to user, Controller - handles the input from the user and interacts with the needed parts.
        - Advantages
            - Decouples components and allows for efficient code reuse
            - Provides clear structure to the software
        - Disadvantages
            - Increases the complexity of a software product which may lead to many unnecessary updates for user actions
            - Code has new layers added to it within this pattern, making it harder to navigate
    - MicroServices Architecture: separating the application into ‘independent’ domains. The application is developed as a collection of services.
        - Advantages:
            - High decoupling of components
            - Strong resilience to failure
        - Disadvantages:
            - Complex environment to manage: typically multiple teams, rent speeds, service versioning, etc.
            - Interfaces need strict design to prevent problems
    - Serverless: CC vendors are offering a huge portfolio of the so called ‘serverless’ services, which can simplify our workflow and architecture. They can cover multiple backend functionalities.
        - Advantages:
            - Highly flexible and open to change
            - Very well-defined interfaces (generally provided by the vendor of the service)
        - Disadvantages:
            - Requires better distributed monitoring.
            - We rely significantly on the vendor, and on the security capabilities of the platform
        
    
    API: enables two applications to talkbetween each other. It is a way to expose inbound endpoints to your application using HTTP
    
    REST(ful) API: API that conforms to the constraintsof REST architectural style and allows for interaction with RESTful web services.
    
    ### Application Architecture Principles:
    
    **Twelve-factor App**
    
    - **Codebase**: One codebase tracked in revision control, many deploys
        - Using Git/Github
    - **Dependencies**: Explicitly declare and isolate dependencies
        - Recommended use of packaging system for distributing libraries
    - **Config**: Store config in the environment
    - **Backing services**: Treat backing services as attached resources
    - **Build, release, run**: Strictly separate build and run stages
    - **Processes:** Execute the app as one or more stateless processes
    - **Port binding:** Export services via portbinding
    - **Concurrency**: Scale out via the process model
    - **Disposability:** Maximize robustness with fast startup and graceful shutdown
    - **Dev/prod parity**: Keep development, staging, and production as similar as possible
    - **Logs**: Treat logs as event streams
    - **Admin processes**: Run admin/management tasks as one-off processes
    

## Continuous Integration, Delivery, Docker, IAAC

### Continuous Integration

**Continuous Integration**: Mind set and team strategy where members of a team integrate their work frequently.

- Reduces merge conflicts
- Elements
    - Version Control
    - Branching Strategy
    - Automated build
- Goals
    - Harness Collaboration
    - Enable Parallel Development
    - Minimize integration Debt
    - Act as a quality gate
    - Automate everything

What happens when there is no continuous integration:

- Long Development cycles
- High Build Failures/bug count
- Limited communication and collaboration

Inner loop: Engineering Productivity

- Individual Developer process
- Code → build → test → check-in

Outer Loop: DevOps Productivity

- CI → Continuous Delivery → Maintenance

Mono-Repo: All source code is kept in a single repo

Multi-repo: organizing projects into their own separate repositories

Feature Branching: Use to develop features in isolation

- Allows multiple developers to work together on the same feature
- Can be used with trunk based branching

Trunk-based branching: developers collaborate on code in a single branch called ‘trunk’ *, resist any pressure to create other long-lived development branches by employing documented techniques. They therefore avoid merge hell, do not break the build, and live happily ever after.

Git pull requests: Create/clone repo → Create branch → Push commits → Link work items → push to remote branch → Update code with fetches and pull → Submit PRs → Review code with PR → Review history → Trace code to work items

Automated builds: Used to build code with the following common activities

- Code standards checking
- Download dependencies
- build code
- Unit testing
- Code Coverage analysis
- CredScan
- Static code analysis
- Open source component scan
- In memory validation
- Create deployable package

### Continuous Delivery

**Continuous Delivery:** produce software in short cycles, helping to ensure that the software can be reliably released quickly, reliably, at any time, following a repeatable and sustainable process

**Automated deployments**: Deployments are scripted or automated via an automated deployment too

- Deployment automation artifacts are stored and maintained in the source control system

**Trunk Production Ready**: Automated deployments can take place reliably, on-demand, at any time

- Master is always production ready

**Canary Deployments**: Make features incrementally available to end users. Helps low-risk collection of feedback

**Feature flags**: branching point in the code execution path. Used to determine whether a feature should be made available at runtime to one or more users.

**Blue-Green Deployments**: management of infrastructure (networks, virtual machines, load balancers, and connection topology) in a descriptive model, using the same versioning as source code

### Docker

Container: isolated area of an OS with some limits on how many resources it can use.

- Image: A package with everything needed to create a container
- Container: An instance of a Docker image
- Dockerfile: Contains instructions for how to build an image
- Tag: Label applied to images
- Layer: Result of an instruction as defined in the Dockerfile
- Container engine: Allows you to build, start, or stop containers (e.g. docker, containerd)
- Registry: A place to store your images (e.g., Docker Hub, ACR, etc.)

### IAAC with CARML

Module: building block for Infrastructure as Code deployments

- generalized and built for maximum flexibility
- Using pre-defined default values
- Comes with detailed documentation

CARML: Common Azure Resource Modules Library

- Developed in Bicep

## Continuous Security And Operations

### Continuous Security

Continuous Security: practice that assures security is an integral part of the software delivery lifecycle

- security in DevOps should cover a holistic view of security including security culture, secure software delivery, and secure infrastructure.
- Elements:
    - Automation
    - Shifting left
    - Continuous improvement

Security Pilars:

- Identify: organizational understanding of managing cybersecurity risk to systems, people, assets, data, and capabilities.
- Protect: ability to limit or contain the impact of potential cybersecurity events and outlines safeguards for delivery of critical services.
- Detect: activities to identify the occurrence of a cybersecurity event in a timely manner.
- Respond: activities to take action regarding a detected cybersecurity incident. Like: Managing Communications during and after an event with stakeholders, law enforcement
- Recover: maintain plans for resilience and to restore services impaired during cybersecurity incidents.

Security DevOps: combines the security culture with DevOps by making security principles and practices an integral part ofDevOps and placing continuous monitoring and analytics at the core while maintaining improved efficiency and productivity.

Security Culture: set of values, shared by everyone in an organization, that determine how people are expected to think about and approach security.

### Best Practices and Frameworks

SAFEcode: industry forum where business leaders and technical experts come together to exchange insights and ideas on creating, improving, and promoting scalable and effective software security programs.

- Fundamental practices:
    - **Application Security Control Definition**: Identifying and managing Application Security Controls (ASCs) or security requirements and security issues are essential aspects of an effective secure software development program
    - **Design**
    - Secure Coding Practices
    - Testing and Validation
    - Manage Security Findings
    - Vulnerability Response and disclosure
    - Planning the Implementation and Deployment of Secure Development Practices

SAFEcode: industry forum where business leaders and technical experts come together to exchange insights and ideas on creating, improving, and promoting scalable and effective software security programs.

- Fundamental practices:
    - **Application Security Control Definition**: Identifying and managing Application Security Controls (ASCs) or security requirements and security issues are essential aspects of an effective secure software development program
    - **Design**
    - Secure Coding Practices
    - Testing and Validation
    - Manage Security Findings
    - Vulnerability Response and disclosure
    - Planning the Implementation and Deployment of Secure Development Practices

### Continuous Operations

**Continuous Operations**: method by which a business maintains continuity of output to internal systems and customers through an uninterrupted delivery of critical services or functions

**Site Reliability Engineering**: discipline devoted to helping an organization sustainably achieve the appropriate level of reliability in their systems, services, and products, while embracing rapid change

- SLI: Service Level Indicator
- SLO: Service level Objective
- User Journey: All dependencies in the path of the user action
- MTTx: Mean time to ____

Monitoring: 

- types:
    - Application: User experience
    - Capability: System Availability
    - Fault Tolerance: Transient, permanent, byzantine faults

Release engineering: Deliver new service and features

- Managing risk with data
- Deployment Strategy
- Design for servicing
- Configuration Management
- SHift-right testing

## Continuous Quality and Improvement

**Continuous Quality**: fostering a quality culture and helping to ensure that teams are creating an unparalleled user experience, building features that fit the market’s timing, and enabling the characteristics of an application that deliver value faster than they create technical debt.

**Test driven Development**: development practice that includes the creation of automated unit tests prior to implementation of the code.

- Write test case → Test fails → Develop passing code → Test passes → refactor and repeat

**Test automation**: one of the core activities inDevOps, a key aspect in driving the goal of faster delivery of value to customers.

- Automation should consider both Functional andNon-functional testing, but also the many layers of the application/system to be tested.

Unit tests: Small, single unit coverage tests

- Done at build time

Integration tests: 1+ components integration tests

- Done after build/deployment

System level tests: System level

- Done at full deployment

**Continuous Improvement:**

Measurement: Learning → Experiment → Hypothesis

- Measurement: Should lead to positive change
- Feedback: Evolve to practice of continuous learning and feedback
- Improvement: Continuous Improvement on software delivery performance

Value Stream: sequence of activities an organization undertakes to deliver on a customer request.

Value Stream Mapping: practical and highly effective way to learn to see and resolve disconnects, redundancies, and gaps in how work gets done.

Continuous Improvement through KATA:

- Grasp the current condition
- Conduct experiments to get there
- Establish your next target condition
- Get the direction or challenge

## Culture pt. 2

**Culture**: a pattern of responses discovered, developed, or invented during the group's history of handling problems

Westrums Typology:

- Pathological: Power oriented
- Bureaucratic: Rule oriented
- Generative: Performance Oriented

**Why do DevOps initiatives Fail**: 80% dont scale for non technical reasons

- a result of in proper culture

**Transformational Leadership**:

- Vision
- Inspirational Communication
- Intellectual Stimulation
- Supportive Leadership
- Personal Recognition

**Transformational Leader Principals:**

- Leadership Mindset
- Customer Focused
- Lean Thinking
- System thinking
- Remove Waste
- Growth Mindset
- Continuous Improvement
- Shift-left testing
- Security Mindset
- Hypothesis driven development
- Live-site mindset
- Measure outcomes, not activity