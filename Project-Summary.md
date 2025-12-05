## Team Member Contributions

| Team Member | Contribution Summary |
|-------------|----------------------|
| Adham       | Workflow page, Resume and job description parsing, Research, RAG, Fixing bugs, Testing |
| Marwan         | Interview page, Backend, Database, Research, Video, RAG, Fixing bugs, Testing |
| Mohamad     | UI, Signup/Login, Documentation, Presentation, Create Plan, Fixing bugs, Testing |
| Anas     | RAG, Set up Staging and Production Environments, Set up CICD and workflows, Fixing bugs, Documentation, Presentation, Testing |

## Challenges Considered & Resolved

- **User Authentication Flow** – Decided between OAuth and custom implementation. Chose OAuth for simplicity and security.
- **Resume Parsing Accuracy** – Resolved inconsistencies in resume section identification by using PDF Parser and DOCX.
- **UI/UX Feedback** – Improved design based on user feedback.
- **Avoiding Costs** – Used tools and frameworks to avoid costs. Gemini is an example of an AI model to avoid costs.
- **App Deployment** – Multiple services deployed together, such as frontend, backend, and rag/n8n. This was accomplished using koyeb.

## Estimated Time Spent Per Member

| Team Member | Time Spent (hrs) | Semesters | Key Tasks | 
|-------------|------------------|-----------|-----------|
| Adham       | 100               | 2 | Workflow, Resume and job description parsing, Research, Testing |
| Marwan         | 100             | 2 | Interview page, Backend, Database, Research, Testing |
| Mohamad     | 100               | 2 | UI, Signup/Login, Documentation, Presentation, Testing |
| Anas     | 50                | 1 | RAG, Set up staging and prod, Fixing bugs, Documentation, Presentation, Testing |

* Meeting Hours and Notes located in codespace

## Documents Produced

| Document Name | Description | Link |
|---------------|-------------|------|
| Capstone Business Architecture.pdf  | Business Architecture | https://github.com/RadwanJunior/Interviewly-Intelligent-Job-Interview-Preparation-System/blob/main/Capstone%20Business%20Architecture.pdf |
| AI Module Research.pdf | AI Module Research | https://github.com/RadwanJunior/Interviewly-Intelligent-Job-Interview-Preparation-System/blob/main/AI%20Module%20Research.pdf |

## Semester 1 Progress

We have achieved what we planned for the first semester. We successfully completed the foundational components of our application, including signup/login, resume upload, job-description upload, step navigation, parsing, question generation, audio interview, and preliminary UI/UX. Our internal goals of setting up core workflows and creating a scalable architecture have been met.

## Plan for Second Semester

In the second semester, we plan to enhance the application's AI capabilities by developing a RAG (Retrieval-Augmented Generation) Model. This will enhance question generation while using specific external knowledge sources. We will also implement a mock interview simulator with video input, allowing for tone and voice feedback. We also plan on implementing various testing strategies and principles to make sure our application is properly functioning as intended. Additionally, we aim to prepare for deployment and consider scalability and accessibility features to make the platform production-ready.

## Semester 2 Progress

During the second semester, the team focused on completing the core intelligence, reliability, and deployment components of the platform. We successfully implemented our RAG (Retrieval-Augmented Generation) model, which significantly improved the accuracy and contextual relevance of interview question generation and feedback. In addition, we developed the Create Prep Plan feature, one of the core functionalities of the application, allowing users to generate structured and personalized interview preparation plans. On the quality assurance side, we established a comprehensive testing framework that included both unit tests and integration tests. This resulted in 100% backend coverage and 80% frontend coverage, ensuring high reliability and maintainability across the system. Throughout the semester, we also systematically addressed and resolved existing issues and bugs, improving overall system stability. Finally, we completed the full deployment of the project, successfully integrating the frontend, backend, and RAG services into a functioning production-ready environment.

Real-time Interview Flow:

<img width="432" height="465" alt="Screenshot 2025-12-01 at 12 00 23 AM" src="https://github.com/user-attachments/assets/b2b8ef53-6852-4761-82f3-ed907741d660" />

## Quality Assurance

Tools used:

* Jest
* Pytest
* Playwright

QA Cycle:

<img width="578" height="221" alt="Screenshot 2025-12-01 at 12 52 35 AM" src="https://github.com/user-attachments/assets/39925f59-424c-4bb0-a2d7-663b52dd7311" />


## Lessons Learned

Throughout the development of this project, we gained several key insights that shaped both our technical approach and our understanding of efficient team workflows. One of the most significant lessons was that building with scalability in mind does not need to be costly; by choosing the right tools, we were able to design a system capable of growing without incurring unnecessary expenses. We also learned the substantial value of automation workflows—integrations such as n8n and automated pipelines saved considerable time and effort, allowing the team to focus more on solving core development challenges rather than repeating manual tasks. Additionally, implementing a RAG-based model demonstrated the potential of targeted AI. By grounding responses in curated external knowledge, we were able to personalize interview preparation and enhance the quality of generated content beyond what traditional models offer. Together, these lessons strengthened our technical decision-making and improved the overall maturity of our development process.

