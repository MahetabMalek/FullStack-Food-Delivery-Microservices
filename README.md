# FullStack-Food-Delivery-Microservices
This repository documents the development and deployment of a FullStack Food Delivery App MVP, leveraging a microservices architecture. The project covers the entire Software Development Lifecycle (SDLC), from local coding to automated production deployment, showcasing real-world enterprise development practices.

Tools and Techniques Covered

Core Application Stack:

    Frontend: Developed using Angular and TypeScript.

    Backend: Built using a microservices approach with Spring Boot and REST APIs.

        Four microservices: Restaurant Listing, Food Catalog, User, and Order.

        Service discovery via Eureka Server.

Data Management:

    Relational Database: Amazon RDS for SQL (used for Restaurant Listing and User services).

    NoSQL Database: MongoDB Atlas (used for the Order service).

Quality Assurance:

    Unit Testing: Implemented using JUnit.

    Code Quality: Integrated Sonar checks for comprehensive code analysis.

Deployment & DevOps:

    Containerization: Docker is used to encapsulate both frontend and backend applications for portability and consistency.

    Cloud Platform: AWS (Amazon Web Services) is the chosen cloud environment.

    Orchestration: Deployment is managed on EKS (Elastic Kubernetes Service), AWS's managed Kubernetes service.

    Routing & Availability: Elastic Load Balancer (ELB) acts as the entry point for intelligent traffic routing.

    Continuous Integration (CI): Jenkins (deployed on an AWS EC2 instance) handles automated building, testing, and quality checks upon code push to GitHub.

    Continuous Deployment (CD): Argo CD is used for seamless, automatic delivery of new code to the Kubernetes cluster.
