# Outline
Our project aims to develop an AI-driven interview preparation tool that customizes questions based on a user’s resume, the job posting, and company-specific insights gathered from publicly available sources. This tool will help candidates better prepare for interviews by simulating tailored and realistic interview scenarios!


# Team Members and Their Roles
* Adham Radwan (aradw009@uottawa.ca | 300224504): Lead AI Developer, responsible for creating the AI question-generation engine. 
* Marwan Mashaly (mmash102@uottawa.ca | 300228296): Project Manager, oversees progress and ensures deadlines are met. 
* Mohamad Bayaa (mbaya053@gmail.ca | 300251448): Full-Stack Developer, manages the user interface and backend integration.
* Anas Taimah (ataim047@uottawa.ca | 300228842): QA Developer, leads testing for the application.


# Customer
* Name: Ibrahim Bayaa
* Email: ibayaa@gmail.com
* Affiliation: PM Consultant, Interested in using the product


# Objectives
Benefits to the Customer:

* Provides tailored interview preparation based on unique user inputs such as resume and job description.
* Enhances confidence and readiness for job interviews.
* Offers insights into company culture and common interview questions.

Key Things to Accomplish:

* Develop a robust AI engine that generates context-specific interview questions.
* Integrate resume parsing and job posting analysis.
* Create an intuitive user interface for ease of use.

High-Level Requirements:

* Resume & job description upload
* AI-generated interview questions
* Simulated interview experience with recorded responses
* AI-driven feedback & improvement suggestions

Criteria for Success:

* Accurate and relevant question generation.
* Positive user feedback on preparation quality.
* Deployment of a functional Minimal Viable Product by the end of the project.
* Polished final product


# System Architecture
The system leverages advanced AI techniques, including Retrieval-Augmented Generation (RAG) and generative AI, to provide personalized and comprehensive interview preparation materials.

Frontend:

* Framework: Next.js
* Features: Resume upload, question preview, and feedback section.

Backend:

* Framework: Python
* Features: API for question generation and data retrieval.

AI Engine:

* Model: Gemini

Database:

* Type: Supabase (PostgreSQL)
* Stores: User data, resumes, and company-specific data.

Scraper Module:

* Tool: Gemini
* Purpose: Extract company-specific data from public forums and websites.

Expected Diagram:

<img width="770" alt="image" src="https://github.com/user-attachments/assets/e4e09eb6-cfc6-4738-879a-727bf1f7c097" />

Final Diagram:

<img width="393" height="467" alt="Screenshot 2025-11-30 at 11 16 55 PM" src="https://github.com/user-attachments/assets/9d8d18ab-06b5-49c8-848a-11af0bd2300a" />


Key components include:

* Frontend: User interactions like uploads and question previews.
* Core Backend: Central hub for handling requests and routing them to modules.
* Doc Parsing: Processes resumes and job descriptions.
* AI Engine: Generates interview questions using RAG and embeddings.
* Database: PostgreSQL for structured data and Pinecone for embeddings.
* Scraper Module: Component to gather company-specific data.

# Anticipated Risks
Engineering Challenges:

* Difficulty in ensuring accurate and relevant AI-generated questions.
* Integration of multiple data sources into a seamless user experience.
* Balancing processing speed with detailed analysis.
* Deploying all services, including frontend, backend, and rag/n8n

Other Risks:

* Limited availability of high-quality data for specific companies.
* Potential for overfitting the AI model to specific data subsets.
* Testing all application features and ensuring safety


# Legal and Social Issues
* Privacy: Ensuring that user-uploaded resumes and data are stored securely and comply with privacy laws.
* Bias: Avoiding AI-generated questions that reflect bias from training data.
* Copyright: Avoiding unauthorized use of company-specific data scraped from the web.


# Initial Plans for First Release

Setup Tools:

* Development Environment: GitHub repository for version control, with Visual Studio Code as the primary IDE.


Frameworks and Libraries

* Frontend: Next.js for building a modern, interactive user interface.

* Backend: Python for managing the server-side logic and AI/ML components.

* Database: Supabase (PostgreSQL) for structured data storage.

* PDF and DOC Parsing: PDF Parser and DOCX libraries for extracting resume information.


Minimal Viable Product Goals:

* Signup/Login
* Basic question-generation capability.
* User upload functionality for resumes and job postings.
* Audio interviews


Testing Strategy:

* Unit and integration testing
* A/B testing for UI/UX optimization
* Security testing to protect user data
* Feedback loops with early adopters
* AI model refinement based on user interactions


# Second Phase Plans

Now that the core foundation of the application is functional, the second phase of development will focus on enhancing intelligence, expanding interaction modes, and improving personalization. Our goals are to evolve the platform from a basic mock interview tool into a fully adaptive AI coaching system.


Second Phase Goals:

* RAG Model: Implement retrieval-based AI to generate more context-aware interview questions.
* Video Interviews: Add a video interview mode using webcam recording.
* Interview Planning: Generate personalized study plans based on the user’s target role and timeline.
* QA and Testing: Improve reliability through structured testing and quality checks.
* Deployment: Deploying all services


Testing Strategy:

* Expand mock datasets to cover multiple job categories
* Conduct live evaluations with early adopters
* Introduce automated regression testing for AI answer consistency
* Use staged rollouts for interview modes (Text → Audio → Video)

QA Cycle:

<img width="578" height="221" alt="Screenshot 2025-12-01 at 12 52 35 AM" src="https://github.com/user-attachments/assets/39925f59-424c-4bb0-a2d7-663b52dd7311" />


# Design 

Throughout the development process, we made several key design decisions to ensure a consistent, user-friendly experience. One of our main choices was adopting a clean, modern interface with a white and green theme. Green was chosen because it represents growth, opportunity, and a sense of progress, perfectly aligning with the goal of helping users prepare for job interviews. We emphasized clarity and accessibility by using readable fonts, soft shadows, and rounded components to create a welcoming and professional feel. We also opted for a step-by-step workflow layout, allowing users to navigate the process without feeling overwhelmed. Reusability and modularity were also top priorities in our UI component design, which influenced our decision to use a consistent card-based layout.