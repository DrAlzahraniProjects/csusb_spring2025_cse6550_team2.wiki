 # Software Requirements Specifications

for

SE CSUSB Study Abroad chatbot

Prepared by

| Name | e-mail |
|------|----------------------------------|
| Sathish Konda | ([sathish.konda6791@coyote.csusb.edu](sathish.konda6791@coyote.csusb.edu))
|Konijeti, Balaji|([balaji.konijeti2550@coyote.csusb.edu](balaji.konijeti2550@coyote.csusb.edu))

Group Name: [csusb_spring2025_cse6550_team2](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2)

Instructor: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/faculty/nabeel-alzahrani)

Course: CSE 6550: Software Engineer Concepts Spring 2025
---

# Table of Contents
## **Revision History**

<p style="margin-left: 20px;">
1 <a href="#1-introduction">Introduction</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;1.1 <a href="#11-purpose">Purpose</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;1.2 <a href="#12-document-conventions">Document Conventions</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;1.3 <a href="#13-intended-audience-and-reading-suggestions">Intended Audience and Reading Suggestions</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;1.4 <a href="#14-product-scope">Product Scope</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;1.5 <a href="#15-references">References</a><br>
2 <a href="#2-overall-description">Overall Description</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.1 <a href="#21-product-perspective">Product Perspective</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.2 <a href="#22-product-features">Product Features</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.3 <a href="#23-user-classes-and-characteristics">User Classes and Characteristics</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.4 <a href="#24-operating-environment">Operating Environment</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.5 <a href="#25-design-and-implementation-constraints">Design and Implementation Constraints</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.6 <a href="#26-user-documentation">User Documentation</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;2.7 <a href="#27-assumptions-and-dependencies">Assumptions and Dependencies</a><br>
3 <a href="#3-external-interface-requirements">External Interface Requirements</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;3.1 <a href="#31-user-interfaces">User Interfaces</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;3.2 <a href="#32-hardware-interfaces">Hardware Interfaces</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;3.3 <a href="#33-software-interfaces">Software Interfaces</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;3.4 <a href="#34-communication-interfaces">Communication Interfaces</a><br>
4 <a href="#4-system-features">System Features</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;4.1 <a href="#41-system-feature-1-query-answering">System Feature 1: Query Answering</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;4.1 <a href="#42-system-feature-2-clickable-citation-links">System Feature 2: Clickable Citation Links</a><br>
5 <a href="#5-other-nonfunctional-requirements">Other Nonfunctional Requirements</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;5.1 <a href="#51-performance-requirements">Performance Requirements</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;5.2 <a href="#52-safety-requirements">Safety Requirements</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;5.3 <a href="#53-security-requirements">Security Requirements</a><br>
&nbsp;&nbsp;&nbsp;&nbsp;5.4 <a href="#54-software-quality-attributes">Software Quality Attributes</a><br>
6 <a href="#6-other-requirements">Other Requirements</a><br>
7 <a href="#7-appendices">Appendices</a>
</p>

## **Revision History**

| Name | Date | Reason for Changes | Version |
|------|------|-------------------|---------|
| Sathish Konda | 2025-04-22 | Updated SRS Documentation (markdown) | [446135a] |
| Sathish Konda | 2025-02-19 | Created SRS Documentation (markdown) | [Initial] |



  
# 1. Introduction
 The Software Requirements Specification (SRS) describes the requirements of the CSUSB Study Abroad Chatbot, an AI-powered virtual assistant designed to help students, faculty, and staff navigate various services at California State University, San Bernardino (CSUSB). This chatbot serves as a support system, providing instant answers to frequently asked questions related to admissions, financial aid, class schedules, campus resources, and more. By integrating natural language processing (NLP) and Large Language Model Meta AI (LLaMA), the chatbot enhances user experience by offering quick and accurate responses, reducing wait times, and ensuring that students can access critical information anytime, anywhere. Whether you're looking for details on campus events, academic policies, or student services, the CSUSB Chatbot is a reliable and efficient tool that improves engagement and streamlines communication within the university community.
# 1.1 Purpose
The purpose of this document is to define the software requirements system(srs) for the development of the CSUSB Study Abroad chatbot. The chatbot will assist users by providing automated responses to study abroad-related inquiries, improving access to essential information and streamlining the process for students. By delivering accurate details on study opportunities, visa requirements, scholarships, application processes, and cultural adaptation, the chatbot aims to enhance service efficiency and reduce the manual workload on university staff.

# 1.2 Product Scope
The CSUSB Study Abroad chatbot is an intelligent virtual assistant specifically designed to simplify the process of obtaining study abroad information at CSUSB. By leveraging artificial intelligence through the Groq API, it provides students with real-time answers to their questions, eliminating the need to sift through extensive university websites or wait for email responses. The chatbot is built with efficiency in mind, incorporating features such as caching to optimize performance. Its deployment via Docker ensures platform compatibility and ease of installation, making it accessible on multiple devices. In the future, enhancements like multilingual support and voice interaction may be integrated to further improve the user experience and accessibility.

# 1.3 Intended Audience and Reading Suggestions
The intended audience for this document includes developers, university IT administrators, study abroad advisors, and students. Developers will find the technical details necessary for implementing the chatbot, including API integration and deployment instructions. The IT team responsible for maintaining the system will benefit from sections discussing security, performance, and scalability. University staff managing study abroad programs can use this document to understand how the chatbot enhances student engagement and how they can update chatbot responses. Lastly, students—while not the primary audience for this document—will ultimately interact with the chatbot, benefiting from its ability to provide instant and accurate study abroad guidance. Readers are encouraged to review sections relevant to their roles, starting with the introduction for an overview before diving into specific technical or functional details.

# 1.4 Document Conventions
This document uses IEEE SRS guidelines for format and structure. Headings are indicated by # for markdown compatibility.

# 1.5 References
CSUSB Study Abroad Office Website
Provides current study abroad program information.
URL: https://www.csusb.edu/study-abroad

Groq API Documentation
Technical reference for AI integration.
URL: https://docs.groq.ai/

CSUSB IT Security Guidelines
Outlines security policies and data protection measures.
URL: https://www.csusb.edu/it-security

Contributions by all team members and advisor inputs.

---
# 2. Overall Description
# 2.1 Product Perspective
The CSUSB Study Abroad chatbot will function as a web-based service that streamlines access to study abroad information for university students and staff. It serves as a self-service tool, allowing users to quickly resolve common inquiries about study abroad programs, visa requirements, scholarships, and application processes through an interactive chat interface. The chatbot will integrate with existing CSUSB study abroad systems and databases to deliver accurate and timely responses.

# 2.2 Product Features
The CSUSB Study Abroad Chatbot offers several key features to make it easy for students to get the information they need. It provides quick, AI-powered answers to questions about study abroad programs by using the Groq API with LLaMA-3. The chatbot keeps track of ongoing conversations, prevents overload  and lets users rate responses for improvement. It also connects with external study abroad resources to ensure that program details and application information are always current.

# 2.3 User Classes and Characteristics
The primary users of the chatbot can be categorized into three main groups: students, CSUSB staff, and developers. Students form the largest user base, utilizing the chatbot to obtain information regarding study abroad opportunities. They require an intuitive and responsive system capable of answering their questions accurately. CSUSB staff, particularly those in the Study Abroad Office, interact with the chatbot by maintaining and updating response databases to ensure information remains current. Developers and IT administrators oversee the chatbot’s technical implementation, performance optimization, and security measures, ensuring its functionality remains stable and reliable over time.

# 2.4 Operating Environment
The CSUSB Study Abroad chatbot is a web application built with Streamlit and Python. It runs in a Docker container, ensuring reliable performance on both university servers and cloud platforms. Users can access it from any device with an internet connection through desktop, tablet, or smartphone.
# 2.5 Design and Implementation Constraints

The CSUSB Study Abroad chatbot offers advanced AI features but has some limitations. It relies on the Groq API, so its performance depends on the API's uptime and rate limits. The system must follow these limits to prevent too many requests from overwhelming it. It also needs strong security measures to handle user input safely and avoid vulnerabilities like injection attacks or unauthorized access. Finally, the chatbot must comply with university data privacy policies and not store personal information.

# 2.6 User Documentation
To assist users in understanding and effectively using the chatbot, comprehensive documentation is provided. This includes Readme and SRS Document where user get to know all about the csusb study abroad chatbot .These documents ensure that both end-user and developers have everything they need to easily understand, install, and use the chatbot. Whether accessing quick study abroad information or contributing to improvements, users can rely on these resources for guidance.

# 2.7 Assumptions and Dependencies
The success of the CSUSB Study Abroad chatbot depends on a few key assumptions and dependencies. We assume that CSUSB’s servers and IT systems are always available and stable, so users can reliably access the chatbot. We also assume that the chatbot will be built using Python and hosted on CSUSB servers, which support an API-based virtual assistant. Additionally, the project depends on third-party libraries for natural language processing and machine learning, which will need regular updates to stay compatible and secure. These factors guide the project's development and ensure that the chatbot works as intended.
# 3. External Interface Requirements
# 3.1 User Interfaces
The CSUSB Study Abroad chatbot features an intuitive and user-friendly interface designed for users with varying technical skills. Built using Streamlit, it allows students to submit text-based queries about study abroad programs and receive immediate, accurate responses. Users can also provide feedback to help improve the system over time. Additionally, the chatbot can be hosted locally via Docker, ensuring easy deployment and consistent performance across different environments.
 
# Fig.1 : Low Fidelity Design For CSUSB Study Abroad Chatbot


![Image](https://github.com/user-attachments/assets/1fd53246-d070-4d6b-860b-309610d2faca)






# 3.2 Hardware Interfaces
The CSUSB Study Abroad chatbot does not require specialized hardware for model processing, as all model hardware is managed by Groq. Our only hardware requirements involve hosting the application locally or on a server. While google colab can be used for running the app or containing documentation, they are not intended for testing or development. Additionally, instead of using a database API, the chatbot scrapes the website and converts the data into a vector database for efficient querying.

# 3.3 Software Interfaces
The CSUSB Study Abroad chatbot is built using Python and the Streamlit framework for its user interface, and it is packaged in a Docker container for local deployment on CSUSB servers. It interacts with the Groq AI system via real-time API calls to generate responses. Users access the chatbot through a modern web browser, with no additional software required. Note that in this deployment, the chatbot is hosted locally using Docker, and communications are not encrypted with HTTPS.

# 3.4 Communication Interfaces
The CSUSB Study Abroad chatbot communicates with the AI processing service using RESTful API calls. These interactions use JSON-formatted requests and responses to ensure lightweight and efficient data exchange. Note that in this deployment, the chatbot does not use HTTPS encryption. The system is designed to handle a moderate number of concurrent user requests (support for 500 concurrent users is not a requirement). If the AI API becomes unavailable, error handling mechanisms provide fallback messages and direct users to alternative resources, such as the official CSUSB Study Abroad website.


# 4. System Features
# 4.1 System Feature 1: Query Answering
The chatbot processes and responds to student questions about study abroad opportunities. It uses NLP to understand the question, extracts key information, and sends an API request to the Groq AI model for a context-aware answer. It can handle various queries—from general program details to specific issues like visas, scholarships, and cultural adaptation—and remembers previous messages to maintain a coherent conversation. Note that the system is not designed for FERPA/GDPR compliance and does not need to support 500 concurrent users.
# 4.2 System Feature 2: Clickable Citation Links
After providing an answer, the chatbot automatically appends a “References” section listing clickable citation links to the CSUSB Education Abroad pages that were used to generate its response. Each link corresponds to a specific document or program page retrieved from the vector store, giving students direct access to the original source material for verification and deeper exploration. This approach not only boosts transparency and trust in the information provided but also helps users navigate directly to official program details, application deadlines, and additional resources on the CSUSB site. By integrating citations into every reply, the system ensures that students can effortlessly follow up on any point, confirm accuracy, and access the full context behind each recommendation.

 # Fig.2 : Architecture Design
![SE Architecture](https://github.com/user-attachments/assets/06169a09-be00-4b31-bca5-eeb82269f179)

# 5. Other Nonfunction
al Requirements
# 5.1 Performance Requirements
The CSUSB Study Abroad chatbot responds in under three seconds per query and can handle at least 100 users at once without slowing down, thanks to caching. It also maintains 99.9% uptime, even during busy times like study abroad application deadlines.

# 5.2 Safety Requirements
The CSUSB Study Abroad chatbot prioritizes user safety by following strict data privacy and security protocols. Since it does not store or collect personal data, there is minimal risk of exposing sensitive information. Note that in this deployment, API interactions are not encrypted with HTTPS. Additionally, the chatbot is programmed to detect and ignore inappropriate or harmful messages, ensuring that it stays focused on providing study abroad information.

# 5.3 Security Requirements
Security is crucial for the CSUSB Study Abroad chatbot. API keys for the Groq AI model are stored securely and hidden from unauthorized users. The system uses rate limiting to prevent excessive requests from any one user, reducing the risk of denial-of-service (DoS) attacks. Authentication measures ensure that only authorized administrators can modify responses or access analytics data. Regular security audits are performed to identify and fix vulnerabilities, keeping the chatbot safe and reliable for CSUSB students.

# 5.4 Software Quality Attributes
The CSUSB Study Abroad chatbot is built to ensure a smooth user experience. It is highly scalable through Docker-based deployment, which allows it to run efficiently on various servers. Its reliability is maintained with strong error handling that prevents crashes, and its modular design makes it easy for developers to update and add new features. Additionally, the chatbot prioritizes usability with an intuitive interface that lets students access study abroad information without technical difficulties.


# 6. Other Requirements
Future updates may add new features to enhance the CSUSB Study Abroad chatbot. For example, multilingual support could allow international students to interact with the chatbot in their native language. The chatbot might also integrate with CSUSB’s student portal to offer personalized recommendations based on academic records. Additionally, future versions could incorporate voice recognition technology to enable spoken interactions instead of just text-based ones.

# 7. Appendices
#### Appendix A: Glossary
- **CSUSB Study Abroad chatbot:** The AI-powered virtual assistant that helps CSUSB students access study abroad information.
- **Groq API:** The external API used for generating AI-powered responses.
- **LLaMA-3:** Large Language Model Meta AI, the language model leveraged by the chatbot.
- **Docker:** A platform for containerizing and deploying the application.
- **Streamlit:** A Python framework used to build the interactive user interface.
- **Rate-Limiting:** A security measure that restricts the number of requests a user can make to prevent system overload.
- **WebSocket:** A protocol for real-time communication between the user interface and the server.
- **Retrieval-Augmented Generation (RAG):** A technique that combines document retrieval with AI responses to provide accurate answers.

#### Appendix B: Analysis Models
- **Security Audits:**  
  Regular audits will be conducted using tools such as Burp Suite, ZAP, and Docker Scout.
- **Performance Testing:**  
  The system will undergo performance testing to verify that it can handle at least 100 concurrent users with response times under three seconds.
- **Safety Mechanisms:**  
  The chatbot will implement measures like NeMo Guardrails to enforce safety and interaction rules.
- **Future Work:**  
  Analysis models will be updated as new features (e.g., multilingual support, voice interaction) are integrated, ensuring continuous improvement in response quality, security, and scalability.

#### Appendix C: Meeting Hours and References
- **Meeting Hours:**  
  Every Monday and Friday from 12:00 PM (PST) to 1:00 PM (PST)
- **References:**  
  - **CSUSB Study Abroad Office Website:** Provides current study abroad program information.  
    URL: [https://www.csusb.edu/study-abroad](https://www.csusb.edu/study-abroad)
  - **Groq API Documentation:** Technical reference for AI integration.  
    URL: [https://docs.groq.ai](https://docs.groq.ai)
  - **CSUSB IT Security Guidelines:** Outlines security policies and data protection measures.  
    URL: [https://www.csusb.edu/it-security](https://www.csusb.edu/it-security)
  - **Team Contributions and Advisor Inputs:** Collaborative inputs from all team members and guidance from the course instructor.