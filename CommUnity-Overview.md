# CommUnity Project Overview

**CommUnity** is a crowd-powered mobile application designed to provide users with real-time, local information. It fosters safety, convenience, and community engagement by enabling collaboration to solve everyday problems and stay informed about the local environment.

## Key Features

- **Reporting lost items**
- **Sharing local recommendations**
- **Raising alerts for emergencies**

The application will be developed using **React Native** for cross-platform mobile development, with a backend powered by **Django** or **Node.js**, and **PostgreSQL** for database management. Real-time communication will be implemented through **WebSockets** or **Firebase**, and geolocation services will leverage the **Google Maps API** or **Mapbox**, all hosted on **AWS** or **Google Cloud** for scalability.

---

## Team Members and Their Roles

| Name                  | Role                  | Email                                  | Affiliation                            |
|-----------------------|------------------------|----------------------------------------|----------------------------------------|
| **Shrenil Patel**     | Customer & Stakeholder | [patel.shrenil@gmail.com](mailto:patel.shrenil@gmail.com) | University of Waterloo Software Engineering Alumni |
| **Mostafa Yassine**   | ???                    | [myass025@uottawa.ca](mailto:myass025@uottawa.ca) | University of Ottawa                   |
| **Vivek Bhandari**    | ???                    | [vbhan095@uottawa.ca](mailto:vbhan095@uottawa.ca) | University of Ottawa                   |
| **Teddy-Michael Sannan** | ???                | [tsann010@uottawa.ca](mailto:tsann010@uottawa.ca) | University of Ottawa                   |
| **Jonathan Colasante** | ???                   | [jcola037@uottawa.ca](mailto:jcola037@uottawa.ca) | University of Ottawa                   |

---

## Objectives

### Benefits to the Customer

- Provide a centralized, real-time hub for local information.
- Promote collaboration and safety in the community.
- Enhance accessibility to critical, localized updates.

### Key Goals to Accomplish

- Build a user-friendly interface for reporting and accessing real-time information.
- Integrate geolocation features for location-specific updates.
- Enable secure and scalable real-time communication.

### Criteria for Success

- Achieving a seamless, intuitive user experience.
- Maintaining low latency in real-time updates.
- Ensuring high availability and reliability of the application.

---

## Expected/Anticipated Architecture

### Frontend

- **React Native** for cross-platform mobile development.

### Backend

- **Django** or **Node.js** for business logic and API services.
- **PostgreSQL** for relational database management.

### Real-Time Communication

- **WebSockets** or **Firebase**

### Geolocation Features

- **Google Maps API** or **Mapbox**

### Hosting & Scalability

- **AWS** or **Google Cloud services**

---

## Anticipated Risks

### Engineering Challenges

- Handling real-time updates for a large number of concurrent users.
- Ensuring seamless integration of geolocation features.
- Maintaining cross-platform compatibility and responsiveness.

### Mitigation Strategies

- Use caching and efficient database indexing.
- Employ load balancers and horizontal scaling on AWS/Google Cloud.
- Conduct rigorous testing on multiple device types and OS versions.

---

## Legal and Social Issues

### Data Privacy

- Ensure user data complies with local and international privacy laws (e.g., GDPR, PIPEDA).
- Implement encryption for sensitive data.

### Liability

- Provide disclaimers to limit responsibility for incorrect or outdated user-reported information.

### Social Impact

- Promote constructive use of the platform to avoid misinformation or harassment.

---

## Initial Plans for First Release and Tool Setup

### Development Roadmap

- **Milestone 1**: Develop a prototype with basic features (user login, lost item reporting, and geolocation).
- **Milestone 2**: Implement real-time communication and emergency alert features.
- **Milestone 3**: Conduct extensive user testing and refine the UI/UX.

### Tool Setup

- **Version Control**: GitHub
- **Project Management**: Jira
- **CI/CD**: GitHub Actions
- **Monitoring**: Google Analytics and AWS CloudWatch

### First Release Goals

- Target a **beta launch within three months**.
- Gather user feedback to iterate on features.
