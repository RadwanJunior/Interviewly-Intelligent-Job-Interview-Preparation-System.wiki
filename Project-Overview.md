**# Outline**
Our project aims to develop an AI-driven interview preparation tool that customizes questions based on a user’s resume, the job posting, and company-specific insights gathered from publicly available sources. This tool will help candidates better prepare for interviews by simulating tailored and realistic interview scenarios.


**# Team Members and Their Roles **
• Adham Radwan (aradw009@uottawa.ca | 300224504): Lead AI Developer, responsible for creating the AI question-generation engine. 
• Marwan Mashaly (mmash102@uottawa.ca | 300228296): Project Manager, oversees progress and ensures deadlines are met. 
• Mohamad Bayaa (mbaya053@gmail.ca | 300251448): Full-Stack Developer, manages the user interface and backend integration.


**# Customer**
• Name: Ibrahim Bayaa
• Email: ibayaa@gmail.com
• Affiliation: PM Consultant Interested in using the product


**# Objectives**
Benefits to the Customer:

• Provides tailored interview preparation based on unique user inputs such as resume and job description.
• Enhances confidence and readiness for job interviews.
• Offers insights into company culture and common interview questions.

Key Things to Accomplish:

• Develop a robust AI engine that generates context-specific interview questions.
• Integrate resume parsing, job posting analysis, and web scraping for company-specific insights.
• Create an intuitive user interface for ease of use.

Criteria for Success:

• Accurate and relevant question generation.
• Positive user feedback on preparation quality.
• Deployment of a functional Minimal Viable Product by the end of the project.


**# Expected/Anticipated Architecture**
The system leverages advanced AI techniques, including Retrieval-Augmented Generation (RAG) and generative AI, to provide personalized and comprehensive interview preparation materials.

The solution will help user better prepare given their related personal experiences as well as be ready for company-specific expectations through previous experiences of others, creating a tailored job interview preparation experience!

Frontend:

Framework: React.js
Features: Resume upload, question preview, and feedback section.

Backend:

Framework: Node.js/Spring Boot
Features: API for question generation and data retrieval.

AI Engine:

Model: GPT-based or custom NLP models.
Training Data: Public interview datasets, company reviews, and industry-specific questions.

Database:

Type: NoSQL (MongoDB) or SQL (PostgreSQL).
Stores: User data, resumes, and company-specific data.
Scraper Module:

Tools: BeautifulSoup/Selenium.
Purpose: Extract company-specific data from public forums and websites.


**# Anticipated Risks**
Engineering Challenges:

• Difficulty in ensuring accurate and relevant AI-generated questions.
• Integration of multiple data sources into a seamless user experience.
• Balancing processing speed with detailed analysis.

Other Risks:

• Limited availability of high-quality data for specific companies.
• Potential for overfitting the AI model to specific data subsets.


**# Legal and Social Issues**
• Privacy: Ensuring that user-uploaded resumes and data are stored securely and comply with privacy laws.
• Bias: Avoiding AI-generated questions that reflect bias from training data.
• Copyright: Avoiding unauthorized use of company-specific data scraped from the web.


**# Initial Plans for First Release**
Setup Tools:

• Development environments (e.g., GitHub repository, IDEs).
• Core frameworks and libraries for AI and web development.

Minimal Valuable Product Goals:

• Basic question-generation capability.
• User upload functionality for resumes and job postings.
• Integration of company-specific insights.

Testing:

• Conduct alpha testing with a controlled group of users.
• Collect feedback for iterative improvements.