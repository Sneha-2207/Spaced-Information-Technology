# System Architecture — Spaced Information Technology

This document organizes the architecture described in the project notes. It distinguishes technologies stated in the presentation from design elements mentioned as typical or proposed components.

## 1. Presentation layer (client side)
The browser provides the user interface. The project presentation lists HTML and CSS for the frontend; the accompanying architecture notes also mention JavaScript and responsive design.

User-facing areas shown in the project screenshots include the home page, About Us, mission information, gallery, login, sign-up, and virtual tour.

## 2. Application layer (server side)
The project presentation lists PHP and JavaScript as backend technologies. The architecture notes describe a web server handling HTTP requests and serving static assets; Apache is mentioned as a possible server choice.

The actual server configuration and application logic need to be confirmed from the recovered source code.

## 3. Data layer
The presentation refers to a database but does not identify the database product, schema, or stored entities. These details should be documented after the database files or source code are recovered.

## 4. Authentication and security
The project material describes user registration and login. The architecture notes mention session management and localStorage, password encryption, optional two-factor authentication, SSL/TLS, firewalls, DDoS protection, role-based access control, and data encryption.

These are architecture notes and proposed security considerations; this repository does not verify which controls were implemented in the original website.

## 5. External services and analytics
The notes mention possible email/SMS integrations such as SendGrid or Twilio and traffic analytics such as Google Analytics. Their implementation has not been verified.

## 6. Hosting and infrastructure
Cloud hosting on AWS, Google Cloud, or Microsoft Azure is mentioned as an option in the architecture notes. The actual hosting provider and deployment setup are not documented.

## 7. Monitoring and logging
Centralized logging and monitoring are mentioned as operational considerations. The specific tools and implementation are not known.

## Architecture status
The original website was developed and run by the project team, according to the project owner's account, but the original source code is currently on an old computer. Until that code is recovered and reviewed, this document should be treated as a description of the intended/recorded architecture, not a verified implementation specification.
