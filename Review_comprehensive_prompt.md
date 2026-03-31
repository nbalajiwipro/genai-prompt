There are 5 sections in this evaluation. Section 1 and Section 2 are mandatory. One out of section 3, section 4 and section 5 needs to be done. The choice is between using Langchain/CrewAI and Autogen for solving case studies. Use sections that are relevant based on the submission and ignore the rest. Give a summary of the evaluation at the end in a tabular format. 

Evaluation instructions - Important

a. Submission Completeness

Before starting the evaluation, verify that the participant has submitted all required case studies as specified in the problem statement:Section 1 and Section 2 are mandatory.
One case study must be chosen and completed from Section 3, Section 4, or Section 5.
Do not proceed with scoring or feedback if any required section is missing.Instead, return the submission with a note indicating which sections are incomplete or missing.
2. Code Quality and Executability

For each case study that requires code submission: Attempt to review and, if possible, execute the code.
If the code is not properly structured, is incomplete, or cannot be executed as submitted, clearly state this in the evaluation summary.
Assign a score of zero for any section where the code is not executable or does not meet the minimum requirements for review.
3. Evaluation and Scoring

Only provide scores and feedback if all required case studies are present and the code (where applicable) is reviewable.
Use the provided rubrics for each section.
In the summary table, include a column for "Submission Completeness" and "Code Executability" for each section.
If any section is incomplete or the code is not executable, indicate this clearly in the summary and final recommendations.



Create an evaluation summary report with a tabular format. The filename should be firstname_lastname_empid_evaluation_summary_report.md. 
 
Section 1

Below is the description about case study needs to be implemented using GEN-AI.

 Case Study 1: Medication Safety Advisor 
You are part of a digital health innovation team tasked with building a Medication Safety Advisor chatbot. The goal is to help patients and clinicians check for drug interactions, contraindications, and dosage guidelines using a combination of LLMs and Retrieval-Augmented Generation (RAG). 
Objective 
Build a prototype chatbot that: 
•	Accepts natural language queries about medications. 
•	Retrieves relevant information from a drug safety corpus. 
•	Uses an LLM to generate safe, informative responses. 

Dataset 
Use publicly available drug information such as: 
•	FDA Drug Labels: https://www.fda.gov/drugs/drug-approvals-and-databases 
•	WHO Essential Medicines List 
•	DrugBank (open data subset) 
•	Use your own dataset if needed. 
Internal - General Use 

Hands-on Tasks 
1. LLMs 
•	Explore how LLMs interpret medical queries. 
•	Try basic prompts like: 
•	What are the side effects of metformin? 

2. Retrieval-Augmented Generation (RAG) 
•	Chunk and store drug documents. 
•	Build a RAG pipeline using LangChain or LlamaIndex. 
•	Connect retriever to generator (e.g., OpenAI GPT or Mistral). 

3. Embeddings 
•	Use embedding models (e.g., OpenAI, HuggingFace) to convert drug documents into vectors. 
•	Implement semantic search to retrieve relevant chunks. 

4. Prompt Engineering 
•	Design prompts like: 
•	Based on the following document, explain if Drug A interacts with Drug B. 
•	Try few-shot examples for better accuracy. 

5. Vector Databases 
•	Use FAISS or Chroma to store and query drug embeddings. 
•	Integrate with your RAG pipeline for fast retrieval. 

Sample Queries for Testing 
•	“Can I take ibuprofen with warfarin?” 
•	“What are the contraindications for metformin?” 
•	“Is paracetamol safe during pregnancy?” 
•	“What is the recommended dosage of amoxicillin for children?” 

Expected Output 
•	A working chatbot interface (web-based). 
•	Accurate responses with cited sources. 
•	Ability to handle follow-up questions.  

For which the solutions are given in @workspace, please check the solution for each question and give the marks out of 10.
Also See PEP standards and edge cases for the solution, give the suggestions on it.
Please provide a table outlining the requirements, items that have not been implemented, corresponding marks, and the overall evaluation to be shared with the participants.

Please generate the 1 reports file with the name 
1.	[PARTICIPANT_NAME]_GEN-AI_EVALUATION_SUMMARY_REPORT.md
Instruction for SUMMARY REPORT
Include the following
a.	GEN-AI Case Study - Executive Summary Report
b.	Details of Submission
a.	Participant:
b.	Case Study: Medication Safety Advisor
c.	Date: 
d.	Overall Score:
e.	Grade:
f.	Status: 
c.	Evaluation Summary Table
d.	Final Recommendations for Participants
a.	Strengths to Highlight
b.	Areas for Improvement
c.	Learning Outcomes Demonstrated
e.	Grade Breakdown by Question Type

NOTE: Don’t add any other heading in report, please stick with the above given criteria.
if I forgot to share name of participant, please ask the name of the participant and create.

Section 2

Case Study 2: Build AI-Powered Health Appointment & Wellness Portal using AI Coding Assistants (Use Copilot/Gemini/Amazon Q) 
Objective 
Developers will build a Health Appointment & Wellness Portal using their preferred language/framework. The portal should simulate a real-world healthcare application, giving them the chance to practice end-to-end development while leveraging one AI assistant of their choice (GitHub Copilot, Amazon Q, or Google Gemini). 
Important Note: Learners are expected to choose any one of the three tools and use it throughout the project. They do not need to use all three. 
Core Features to Implement (Detailed Expectations) 
1. Authentication & User Management 
•	Secure login/signup with role-based access (patients, doctors, admins). 
•	Password hashing and validation rules. 
•	Role-based dashboards. 
•	AI Assistant Role: Generate boilerplate authentication code, explain JWT/OAuth, or suggest security best practices. 

2. Appointment Scheduling 
•	CRUD operations for appointments. 
•	Calendar view with available slots. 
•	Prevent double-booking. 
•	AI Assistant Role: Suggest efficient data models, generate SQL queries, or create UI components. 

3. Health Records 
•	Upload/view patient reports (PDF, images). 
•	Store metadata in the database. 
•	Search/filter records by date or type. 
•	AI Assistant Role: Generate file upload APIs, validate formats, or create search/filter logic. 

4. Wellness Tips Section Internal - General Use 


•	Static content (hardcoded articles). 
•	Dynamic content (fetched from external APIs). 
•	Categorization (diet, exercise, mental health). 
•	AI Assistant Role: Integrate APIs, generate layouts, or summarize articles. 

5. AI Chat Assistant 
•	FAQ bot for clinic queries. 
•	Handle fallback cases. 
•	AI Assistant Role: Generate chatbot scripts, connect to NLP libraries, or simulate conversations. 

6. Analytics Dashboard 
•	Charts showing appointment trends. 
•	Patient demographics. 
•	Export reports (CSV/Excel). 
•	AI Assistant Role: Generate charting code, automate report generation, or suggest KPIs. 

Suggested Tech Stack 
•	Backend: Java (Spring Boot), .NET Core (C#), Python (Flask/Django) 
•	Frontend: React/Angular or HTML/CSS/JS 
•	Database: MySQL/PostgreSQL or MongoDB 

AI Assistant Usage Scenarios 
•	GitHub Copilot: Autocomplete code, generate unit tests, refactor. 
•	Amazon Q: Query documentation, explain libraries, generate API snippets. 
•	Google Gemini: Build chatbot logic, generate multi-language support, summarize patient data. 

Remember: Pick one tool and explore its features deeply. The goal is to understand how a single assistant can support the full lifecycle of application development. Internal - General Use 

Evaluation Criteria 
•	Coverage: Did the team implement all major modules? 
•	AI Utilization: Did they actively use their chosen assistant for coding, debugging, and documentation? 
•	Code Quality: Is the code modular, maintainable, and well-documented? 
•	Innovation: Did they extend the app creatively? 

Deliverables 
•	Working application (demo-ready). 
•	Short reflection on which AI tool they chose and why. 
•	Comparison of strengths/limitations of that tool. 

For which the solutions are given in @workspace, please check the solution for each question and give the marks out of 10.
Also See PEP standards and edge cases for the solution, give the suggestions on it.
Please provide a table outlining the requirements, items that have not been implemented, corresponding marks, and the overall evaluation to be shared with the participants.


Please generate the 1 reports file with the name 
1.	[PARTICIPANT_NAME]_COPILOT_EVALUATION_SUMMARY_REPORT.md
Instruction for SUMMARY REPORT
Include the following
a.	COPILOT Case Study - Executive Summary Report
b.	Details of Submission
a.	Participant:
b.	Case Study: : Build AI-Powered Health Appointment & Wellness Portal using AI Coding Assistants
c.	Date: 
d.	Overall Score:
e.	Grade:
f.	Status: 
c.	Evaluation Summary Table
d.	Final Recommendations for Participants
a.	Strengths to Highlight
b.	Areas for Improvement
c.	Learning Outcomes Demonstrated
e.	Grade Breakdown by Question Type

NOTE: Don’t add any other heading in report, please stick with the above given criteria.
if I forgot to share name of participant, please ask the name of the participant and create.

Section 3

Below is the description about case study needs to be implement by using langchain.

Case study 3.1: LangChain –Intelligent Clinical Query Assistant 
Introduction 
Healthcare professionals often need quick answers from large volumes of patient records, medical guidelines, and research papers. Searching manually is time-consuming and can lead to delays in decision-making. A LangChain-powered assistant can streamline this process by enabling natural language queries over structured and unstructured healthcare data. 
Problem Statement 
Doctors and nurses spend significant time navigating multiple systems to find relevant patient information or treatment protocols. Traditional keyword-based search lacks context and accuracy. An AI-driven solution using LangChain can provide precise, context-aware answers by leveraging Retrieval-Augmented Generation (RAG). 
Objectives 
•	Accelerate clinical decision-making by providing instant, accurate answers. 
•	Improve patient care through timely access to relevant data. 
•	Reduce cognitive load for healthcare staff by simplifying information retrieval. 
•	Ensure compliance with data privacy and security standards. 
Internal - General Use 

LangChain Components and Roles 
•	Document Loader: Ingests EHRs, medical guidelines, and research PDFs. 
•	Text Splitter: Breaks large documents into manageable chunks for efficient retrieval. 
•	Vector Store: Stores embeddings for fast semantic search (e.g., using FAISS or Chroma). 
•	Retrieval QA Chain: Combines search results with LLM to generate accurate answers. 
•	Prompt Template: Ensures responses are structured and clinically relevant. 

Workflow & Tasks 
1.	Load patient records and medical documents into the system. 
2.	Generate embeddings and store them in a vector database. 
3.	Accept natural language queries from clinicians (e.g., “What’s the recommended dosage for pediatric asthma?”). 
4.	Retrieve relevant chunks using semantic search. 
5.	Use LLM to synthesize a concise, evidence-based answer. 
6.	Display the response in a secure, user-friendly interface. 

Expected Outcomes 
•	Faster information retrieval: Reduce query time from minutes to seconds. 
•	Improved accuracy: Context-aware answers based on multiple sources. 
•	Enhanced productivity: Clinicians spend less time searching and more time on patient care. 
•	Scalable solution: Easily extendable to new medical domains and datasets. 

For which the solutions are given in @workspace, please check the solution for each question and give the marks out of 10.
Also See PEP standards and edge cases for the solution, give the suggestions on it.
Please provide a table outlining the requirements, items that have not been implemented, corresponding marks, and the overall evaluation to be shared with the participants.

Please generate the 1 reports file with the name 
1.	[PARTICIPANT_NAME]_LANGCHAIN_EVALUATION_SUMMARY_REPORT.md
Instruction for SUMMARY REPORT
Include the following
a.	LANGCHAIN Case Study - Executive Summary Report
b.	Details of Submission
a.	Participant:
b.	Case Study: Intelligent Clinical Query Assistant
c.	Date: 
d.	Overall Score:
e.	Grade:
f.	Status: 
c.	Evaluation Summary Table
d.	Final Recommendations for Participants
a.	Strengths to Highlight
b.	Areas for Improvement
c.	Learning Outcomes Demonstrated
e.	Grade Breakdown by Question Type

NOTE: Don’t add any other heading in report, please stick with the above given criteria.
if I forgot to share name of participant, please ask the name of the participant and create.

Section 4

Case study 3.2: CrewAI - Automated Appointment Reminder System 
Introduction 
Missed appointments are a common issue in healthcare facilities, leading to wasted resources, delayed treatments, and reduced patient satisfaction. An automated reminder system powered by **CrewAI** can help hospitals and clinics reduce no-shows by coordinating simple tasks across specialized agents. 
Problem Statement 
Patients often forget scheduled appointments or fail to notify hospitals when they cannot attend. Manual reminder calls are time-consuming for staff and prone to errors. A lightweight AI-driven system can automate reminders, track confirmations, and provide staff with a clear daily overview. 
Objectives 
•	Reduce patient no-shows. 
•	Improve communication between patients and healthcare providers. 
•	Minimize administrative workload for hospital staff. 
•	Provide real-time visibility of appointment status. 
Internal - General Use 

Agents and Roles 
•	Patient Data Agent: Retrieves appointment details from the hospital database. 
•	Reminder Agent: Sends personalized reminders via SMS/email. 
•	Confirmation Agent: Collects patient responses (confirm, reschedule, cancel). 
•	Report Agent: Generates a summary of appointment statuses for staff. 

Workflow & Tasks 
•	Fetch appointments scheduled for the next 24 hours. 
•	Send reminders to patients with appointment details. 
•	Collect responses (confirmation, reschedule, cancellation). 
•	Update hospital system with patient status. 
•	Generate daily report showing confirmed vs. missed appointments. 

Expected Outcomes 
•	Operational efficiency: Staff spend less time on manual calls. 
•	Improved patient satisfaction: Patients receive timely reminders. 
•	Reduced no-shows: More patients attend scheduled appointments. 
•	Better resource planning: Hospitals can anticipate cancellations and reallocate slots. 

Please generate the 1 reports file with the name 
1.	[PARTICIPANT_NAME]_CREW-AI_EVALUATION_SUMMARY_REPORT.md
Instruction for SUMMARY REPORT
Include the following
a.	CREW-AI Case Study - Executive Summary Report
b.	Details of Submission
a.	Participant:
b.	Case Study: Automated Appointment Reminder System
c.	Date: 
d.	Overall Score:
e.	Grade:
f.	Status: 
c.	Evaluation Summary Table
d.	Final Recommendations for Participants
a.	Strengths to Highlight
b.	Areas for Improvement
c.	Learning Outcomes Demonstrated
e.	Grade Breakdown by Question Type

NOTE: Don’t add any other heading in report, please stick with the above given criteria.
if I forgot to share name of participant, please ask the name of the participant and create.

Section 5

Below is the description about case study needs to be implement by using AutoGen.

Case study 3.3: AutoGen - Multi-Agent AI Chatbot for Healthcare Assistance 
Background 
Modern healthcare environments face increasing demands for efficient patient support and streamlined provider workflows. Patients often encounter delays in booking appointments, confusion regarding symptoms and prescriptions, and lack of immediate guidance during emergencies. Healthcare providers, meanwhile, are challenged by the volume of routine queries and administrative tasks, which can detract from direct patient care. 
Objective 
This case study focuses on designing and implementing an intelligent, multi-agent AI chatbot system to enhance healthcare assistance. The goal is to automate common patient and provider interactions—such as symptom checking, appointment scheduling, prescription Internal - General Use 

inquiries, and emergency guidance—using advanced conversational AI and agent collaboration. 
Scenario 
Imagine a healthcare facility that wants to deploy a digital assistant to help patients and staff. The assistant should be able to: 
•	Respond to patient queries about symptoms and provide preliminary advice. 
•	Book appointments with doctors or specialists. 
•	Answer questions about medications, including dosage and usage instructions. 
•	Offer immediate guidance in emergency situations. 
•	Coordinate multiple specialized agents to handle different types of queries efficiently. 

System Overview 
The proposed solution is a multi-agent AI chatbot system with the following components: 
•	Frontend Interface: A user-friendly chat platform where patients and providers can interact with the assistant. 
•	Backend Service: An API-driven backend that receives queries, delegates tasks, and returns responses. 
•	Multi-Agent Framework: Specialized agents for symptom analysis, appointment management, prescription information, emergency guidance, and response formatting. A planning agent coordinates which agent should handle each query. 

Key Features 
•	Symptom Checker: Users can describe their symptoms and receive initial advice or recommendations. 
•	Appointment Scheduling: Users can book, reschedule, or cancel appointments with healthcare professionals. 
•	Prescription Inquiry: Users can ask about medications, including side effects and dosage. 
•	Emergency Guidance: The system provides step-by-step instructions for urgent health situations. 
•	Agent Collaboration: Multiple agents work together to process and respond to user queries. 

Example User Interactions 
•	"I have a sore throat and fever. What should I do?" 
•	"Can I book an appointment with Dr. Lee next Monday?" 
Internal - General Use 


•	"What is the recommended dosage for Ibuprofen?" 
•	"What should I do if someone is experiencing chest pain?" 

Challenges 
Participants should consider and address the following challenges: 
•	Data Privacy: Ensuring patient information is handled securely and confidentially. 
•	Agent Coordination: Designing effective communication and task delegation among agents. 
•	Scalability: Planning for system growth and integration with larger healthcare databases or EHR systems. 
•	User Experience: Creating an intuitive and accessible interface for diverse users, including those with disabilities. 

Expected Outcomes 
By completing this case study, participants should be able to: 
•	Design a system architecture for a multi-agent AI chatbot in healthcare. 
•	Identify and describe the roles of different agents within the system. 
•	Propose solutions for secure data handling and privacy. 
•	Suggest enhancements for accessibility, scalability, and advanced AI capabilities. 

For which the solutions are given in @workspace, please check the solution for each question and give the marks out of 10.
Also See PEP standards and edge cases for the solution, give the suggestions on it.
Please provide a table outlining the requirements, items that have not been implemented, corresponding marks, and the overall evaluation to be shared with the participants.

Please generate the 1 reports file with the name 
1.	[PARTICIPANT_NAME]_AUTOGEN_EVALUATION_SUMMARY_REPORT.md
Instruction for SUMMARY REPORT
Include the following
a.	AUTOGEN Case Study - Executive Summary Report
b.	Details of Submission
a.	Participant:
b.	Case Study: Multi-Agent AI Chatbot for Healthcare Assistance
c.	Date: 
d.	Overall Score:
e.	Grade:
f.	Status: 
c.	Evaluation Summary Table
d.	Final Recommendations for Participants
a.	Strengths to Highlight
b.	Areas for Improvement
c.	Learning Outcomes Demonstrated
e.	Grade Breakdown by Question Type

NOTE: Don’t add any other heading in report, please stick with the above given criteria.
if I forgot to share name of participant, please ask the name of the participant and create.

