# DriverPass: Business Requirements and System Design

This repository contains my Business Requirements Document and System Design Document for DriverPass, a driver training company. Together they cover the client's needs, functional and nonfunctional requirements, the user interface, assumptions and limitations, a project timeline, UML diagrams (use case, activity, sequence, and class), and the technical requirements for the system.

---

## Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a company owned by Liam. Liam noticed that many people were failing their driver's test and that there weren't enough driving classes available either in person or online, so he started DriverPass to help people prepare.

DriverPass wanted a cloud-hosted web application that customers could use from any computer or mobile device. Customers needed to be able to register an account, choose between three training packages, book two-hour driving lessons, take online classes and practice tests, and view their progress and teacher notes. Staff needed to manage reservations, drivers, and cars, while the system prevented double bookings, logged all reservation changes, controlled access by role, and sent notifications for bookings and DMV updates.

### What did you do particularly well?

I did well at turning the client's needs into clear, organized requirements. I separated the functional requirements by area (accounts, registration and scheduling, packages, training, reports, DMV, and contact), which makes them easy to test later.

I also believe my UML diagrams did a good job of showing the system from different angles:

- Use case diagram: Shows what each actor (Customer, Secretary, Driver, IT Officer, Owner, and the DMV) can do, using include and extend relationships to connect actions like creating a reservation to assigning a driver and car.
- Activity diagrams: Use swimlanes to separate who is responsible for each step. The reservation diagram uses a fork and join so the reservation is saved and the activity is recorded at the same time, and the password reset diagram includes a second path through the IT Officer for users who can't access their email.
- Sequence diagram: Uses alt sections to show the different possible outcomes when creating a reservation, such as an invalid login, no purchased package, or no available driver or car.
- Class diagram: Uses an abstract User class that Customer, Driver, and Employee inherit from, so shared information like name, email, password hash, and role is only defined once. For example, a CustomerPackage class connects customers to the packages they buy.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise how the system handles teacher availability. Right now the Driver class only tracks availability with a true/false value, which can't represent a work schedule. I would add a way for teachers to set their available hours so the system only books them during those times.

### How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I interpreted the user's needs by going through the client interview and picking out what each type of user (customer, secretary, IT, and owner) needed to do. For example, customers need to book lessons online, but some customers call in, so the secretary also needed the ability to add, change, or remove reservations. The owner needed to track who made changes, which became the activity log and downloadable reports. I then carried those needs into the UML diagrams so every requirement had a place in the design. For example, the requirement to prevent double bookings became the "Find available driver and car" step in the reservation activity diagram, and the owner's need to track changes became the ActivityLog class.

Considering the user's needs is important because a system that works perfectly but doesn't do what the users actually need is still a failed system. Designing around the user from the start prevents costly changes later in development and makes sure the final product actually solves the client's problem.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I approach designing software by first understanding the problem and the users before thinking about the technical details. I start by gathering requirements, then separate them into functional and nonfunctional requirements, write down my assumptions and limitations, and then model the system with diagrams before any code is written.

In the future I would keep using these techniques:

- Gathering Requirements: To understand the client's needs directly through interviews and follow-up questions.
- UML diagrams: To model the system from multiple perspectives before development starts.
- Assumptions and limitations: So everyone knows what the design depends on and what it won't cover.
- Gantt charts: To plan the timeline and keep development on schedule.
