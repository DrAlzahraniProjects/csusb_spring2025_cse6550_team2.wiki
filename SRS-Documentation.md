# Software Requirements Specifications

for

SE CSUSB Study Abroad chatbot

Prepared by

Name: Konda, Sathish([sathish.konda6791@coyote.csusb.edu](mailto:sathish.konda6791@coyote.csusb.edu))

Group Name: [csusb_spring2025_cse6550_team2](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2)

Instructor: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/faculty/nabeel-alzahrani)

Course: CSE 6550: Software Engineer Concepts Spring 2025

# Table of Contents
- [Introduction](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#introduction)
- 1.1 [Purpose](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#purpose)
- 1.2 [Document Conventions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#document-conventions)
- 1.3 [Intended Audience and Reading Suggestions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#intended-audience-and-reading-suggestions)
- 1.4 [Product Scope](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#product-scope)
- 1.5 [References](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#references)
[Overall Description](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#overall-description)
- 2.1 [Product Perspective](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#product-perspective)
- 2.2 [Product Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#product-features)
- 2.3 [User Classes and Characteristics](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#user-classes-and-characteristics)
- 2.4 [Operating Environment](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#operating-environment)
- 2.5 [Design and Implementation Constraints](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#design-and-implementation-constraints)
- 2.6 [User Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_spring2025_team2/wiki/SRS-Documentation#user-documentation)
- 2.7 [Assumptions and Dependencies](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#assumptions-and-dependencies)
- [External Interface Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#external-interface-requirements)
- 3.1 [User Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#user-interfaces)
- 3.2 [Hardware Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#hardware-interfaces)
- 3.3 [Software Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#software-interfaces)
- 3.4 [Communication Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#communication-interfaces)
[System Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#system-features)
- 4.1 [System Feature 1: Query Answering](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#system-feature-1-query-answering)
- 4.2 [System Feature 2: Feedback Mechanism](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#system-feature-2-feedback-mechanism)
[Other Nonfunctional Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#other-nonfunctional-requirements)
- 5.1 [Performance Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#performance-requirements)
- 5.2 [Safety Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#safety-requirements)
- 5.3 [Security Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#security-requirements)
- 5.4 [Software Quality Attributes](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#software-quality-attributes)
- [Other Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#other-requirements)
- [Appendices](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team2/wiki/SRS-Documentation#appendices)
# 1. Introduction
 The Software Requirements Specification (SRS) describes the requirements of CSUSB study abroad Chatbot, it is an AI-powered virtual assistant designed to help students, faculty, and staff navigate various services at California State University, San Bernardino (CSUSB). This chatbot serves as a support system, providing instant answers to frequently asked questions related to admissions, financial aid, class schedules, campus resources, and more. By integrating natural language processing (NLP) and machine learning, the chatbot enhances user experience by offering quick and accurate responses, reducing wait times, and ensuring that students can access critical information anytime, anywhere. Whether you're looking for details on campus events, academic policies, or student services, the CSUSB Chatbot is a reliable and efficient tool that improves engagement and streamlines communication within the university community
# 1.1 Purpose
The CSUSB Study Abroad Chatbot is designed to serve as a virtual assistant for students seeking information about study abroad programs. The primary goal is to provide instant, accurate, and comprehensive responses to queries related to study opportunities, visa requirements, available scholarships, application procedures, and cultural adaptation for international education. The chatbot aims to improve accessibility and convenience for students while reducing the workload on university staff by handling frequently asked questions efficiently. By integrating artificial intelligence and natural language processing, this chatbot enhances the user experience by offering real-time assistance, making the study abroad process more manageable and less overwhelming for students.
# 1.2 Document Conventions
This document follows specific conventions to maintain clarity and readability. Key terms and definitions are written in bold to emphasize their importance, ensuring that readers can easily identify critical concepts. Important points and structured lists are occasionally formatted using numbered or bulleted points, but overall, the document maintains a structured, paragraph-based format. Additionally, all references to external sources, such as API documentation and official university policies, follow a standardized citation style to maintain consistency and credibility.
# 1.3 Intended Audience and Reading Suggestions
The intended audience for this document includes developers, university IT administrators, study abroad advisors, and students. Developers will find the technical details necessary for implementing the chatbot, including API integration and deployment instructions. The IT team responsible for maintaining the system will benefit from sections discussing security, performance, and scalability. University staff managing study abroad programs can use this document to understand how the chatbot enhances student engagement and how they can update chatbot responses. Lastly, students—while not the primary audience for this document—will ultimately interact with the chatbot, benefiting from its ability to provide instant and accurate study abroad guidance. Readers are encouraged to review sections relevant to their roles, starting with the introduction for an overview before diving into specific technical or functional details.
# 1.4 Product Scope
The chatbot serves as an intelligent assistant specifically designed to streamline the study abroad inquiry process at CSUSB. By leveraging artificial intelligence through the Groq API, it provides students with real-time answers to their questions, reducing the need for them to search through extensive university websites or wait for email responses. The chatbot is built with efficiency in mind, integrating features such as session management, message cooldowns, and caching to optimize performance. Its deployment through Docker ensures platform compatibility and ease of installation, making it accessible across multiple devices. In the future, additional enhancements, such as multilingual support and voice interaction, may be integrated to further improve user experience and accessibility.
# 1.5 References
The chatbot’s development is guided by multiple references, including the official CSUSB Study Abroad Office website, which provides policies, program details, and eligibility requirements for students. Additionally, the Groq API documentation serves as a technical reference for integrating artificial intelligence capabilities into the chatbot. Other relevant materials include university IT security guidelines to ensure compliance with data protection standards, as well as user experience research on AI-powered chatbots in academic settings to optimize the system’s effectiveness.

# 2. Overall Description
# 2.1 Product Perspective
The chatbot functions as a dedicated virtual assistant specifically tailored to address study abroad inquiries at CSUSB. Unlike traditional static web pages or email-based inquiry systems, this chatbot provides an interactive and dynamic experience, allowing students to receive personalized responses instantly. By leveraging machine learning and natural language processing, the chatbot can understand user intent, provide accurate answers, and improve its response accuracy over time. As an extension of the CSUSB Study Abroad Office’s digital services, it is designed to seamlessly integrate with existing university resources while enhancing accessibility for students.

# 2.2 Product Features
The chatbot offers several key features designed to optimize user experience and efficiency. At its core, it provides AI-powered conversational responses to student queries, ensuring that information is delivered quickly and accurately. It integrates with the Groq API, leveraging LLaMA-3, a powerful language model, to process natural language input and generate context-aware responses. Additional features include session management to track ongoing conversations, message cooldowns to prevent system overload, and a feedback mechanism allowing users to rate chatbot responses. The chatbot also supports integration with external study abroad resources, enabling it to provide up-to-date program details directly from official university sources.

# 2.3 User Classes and Characteristics
The primary users of the chatbot can be categorized into three main groups: students, CSUSB staff, and developers. Students form the largest user base, utilizing the chatbot to obtain information regarding study abroad opportunities. They require an intuitive and responsive system capable of answering their questions accurately. CSUSB staff, particularly those in the Study Abroad Office, interact with the chatbot by maintaining and updating response databases to ensure information remains current. Developers and IT administrators oversee the chatbot’s technical implementation, performance optimization, and security measures, ensuring its functionality remains stable and reliable over time.

# 2.4 Operating Environment
The chatbot is designed as a web-based application powered by Streamlit, a lightweight yet powerful Python framework. It operates on a backend built in Python, making it highly compatible with modern AI integrations. The chatbot is hosted in a Docker container, allowing it to run efficiently on various platforms, including university servers or cloud-based infrastructure. Users can access the chatbot from any device with an internet connection, whether through a desktop browser, tablet, or smartphone. This flexibility ensures that students can seek study abroad information at any time and from anywhere.

# 2.5 Design and Implementation Constraints
While the chatbot offers advanced AI capabilities, its functionality is subject to certain constraints. Since it relies on the Groq API for AI-powered responses, its availability is dependent on external API uptime and service limits. To optimize performance and manage costs, the chatbot must operate within predefined API rate limits, preventing excessive requests from overwhelming the system. Security is another constraint, as the chatbot must handle user input carefully to prevent potential vulnerabilities such as injection attacks or unauthorized API access. Furthermore, the chatbot must be designed to respect university policies regarding data privacy, ensuring it does not collect or store personally identifiable information.

# 2.6 User Documentation
To assist users in understanding and effectively using the chatbot, comprehensive documentation is provided. This includes an integrated FAQ section within the chatbot interface, allowing students to quickly find answers to common questions. Additionally, a user manual is available for CSUSB staff, detailing procedures for updating chatbot responses and troubleshooting common issues. Developers and IT administrators are provided with technical documentation covering deployment, API integration, and security protocols to ensure proper maintenance of the system.

# 2.7 Assumptions and Dependencies
The successful operation of the chatbot is based on several key assumptions. First, it is assumed that users have access to a stable internet connection, as the chatbot requires online connectivity to interact with the AI API. Additionally, the chatbot is dependent on the continued availability and functionality of the Groq API, which powers its response generation capabilities. Another assumption is that university staff will actively maintain and update chatbot responses to ensure accuracy. Finally, the chatbot assumes that users will engage with it for study abroad-related queries, and it is not designed to handle unrelated or complex administrative inquiries.
# 3. External Interface Requirements
# 3.1 User Interfaces
The chatbot features a simple yet intuitive user interface designed to provide a seamless experience for students seeking study abroad information. The interface is primarily chat-based, allowing students to enter queries and receive instant responses in a conversational format. Built using Streamlit, the chatbot interface is lightweight and visually appealing, with a clean layout that ensures easy navigation. The design follows accessibility guidelines, ensuring that students with disabilities can also interact with the chatbot effectively. The UI is responsive, meaning it adapts to different screen sizes, making it accessible from desktop computers, laptops, tablets, and smartphones. Additionally, the chatbot includes an interactive feedback mechanism where students can rate responses, helping improve its accuracy and relevance over time.

# 3.2 Hardware Interfaces
The chatbot is designed to be highly adaptable and does not require specialized hardware for operation. It runs on standard computing devices such as desktops, laptops, tablets, and smartphones, provided they have a modern web browser installed. Since the chatbot is hosted on a Docker container, it can be deployed on university servers or cloud-based platforms, eliminating the need for users to install additional software. The backend processing occurs on a remote server, meaning end-users do not need high-end hardware to interact with the chatbot. The only essential requirement is an active internet connection, as chatbot responses rely on real-time API interactions with the Groq AI system.

# 3.3 Software Interfaces
The chatbot interacts with multiple software components to ensure smooth operation. The backend is built in Python, leveraging the Streamlit framework for front-end interaction. To process student queries, the chatbot relies on the Groq API, which provides AI-generated responses using LLaMA-3, a cutting-edge language model. Communication between the chatbot and the API occurs over secure HTTPS requests, ensuring data integrity and security. The chatbot can also integrate with CSUSB’s existing student information systems to provide personalized recommendations based on a student’s academic background and eligibility for study abroad programs. In future iterations, the chatbot may support additional integrations with Google Calendar for study abroad event scheduling and email notifications for application deadlines.

# 3.4 Communication Interfaces
Communication between the chatbot and the AI processing service occurs through RESTful API calls. These interactions use JSON-formatted requests and responses to ensure lightweight and efficient data exchange. The chatbot operates on HTTPS, encrypting all transmitted data to prevent unauthorized access. Since the chatbot may be deployed in a cloud environment, it is designed to handle concurrent user requests efficiently by using asynchronous processing. Error handling mechanisms ensure that if the AI API is unavailable, the chatbot provides appropriate fallback messages, directing users to alternative resources such as CSUSB’s official study abroad website.

# 4. System Features
# 4.1 System Feature 1: Query Answering
The chatbot’s core functionality is its ability to process and respond to student inquiries regarding study abroad opportunities. When a user enters a question, the chatbot first applies natural language processing (NLP) techniques to analyze intent and extract relevant keywords. It then formulates an API request and sends it to the Groq AI model, which generates an accurate and context-aware response. The chatbot is designed to handle a wide range of queries, from general questions about program availability to specific concerns about visas, scholarships, and cultural adaptation. To enhance accuracy, the chatbot employs a context retention system, allowing it to remember previous messages within the same session and maintain a coherent conversation.

# 4.2 System Feature 2: Feedback Mechanism
To ensure continuous improvement, the chatbot incorporates a feedback system where students can rate responses based on relevance and accuracy. After receiving an answer, users are given the option to provide feedback in the form of a rating (e.g., thumbs up or thumbs down) or by selecting predefined reasons for dissatisfaction, such as “Information is outdated” or “Response is unclear.” This feedback is stored in a database and periodically reviewed by the university IT team and study abroad advisors. The chatbot uses this data to fine-tune future responses, improving its ability to understand and address student queries more effectively over time.

# 5. Other Nonfunctional Requirements
# 5.1 Performance Requirements
The chatbot is designed to provide instant responses, with an average response time of less than three seconds per query. To ensure scalability, the system should be able to handle at least 100 concurrent users without experiencing slowdowns. The use of caching mechanisms reduces redundant API calls, improving response time and minimizing latency. The chatbot should also maintain a 99.9% uptime to ensure availability, particularly during peak periods such as study abroad application deadlines.

# 5.2 Safety Requirements
The chatbot prioritizes user safety by adhering to strict data privacy and security protocols. Since it does not store or collect personal data, there is no risk of exposing sensitive user information. Additionally, all API interactions occur over encrypted HTTPS connections, preventing unauthorized access to transmitted data. The chatbot is also programmed to recognize inappropriate or harmful messages, ensuring that it does not engage in discussions unrelated to its intended purpose.

# 5.3 Security Requirements
Security is a critical aspect of the chatbot’s design. API keys used for accessing the Groq AI model are securely stored and masked to prevent unauthorized use. To protect against potential cyber threats, the chatbot implements rate limiting, preventing excessive requests from any single user to mitigate potential denial-of-service (DoS) attacks. Additionally, authentication mechanisms ensure that only authorized administrators can modify chatbot responses or access analytics data. The chatbot undergoes periodic security audits to identify and resolve vulnerabilities, ensuring that it remains a secure and reliable tool for CSUSB students.

# 5.4 Software Quality Attributes
The chatbot is designed to exhibit several essential software quality attributes, ensuring a smooth user experience. Scalability is achieved through Docker-based deployment, allowing it to run efficiently across different server environments. Reliability is ensured through robust error handling, preventing system crashes or unexpected failures. Maintainability is a key consideration, with a modular codebase allowing developers to easily implement updates and new features. The chatbot also prioritizes usability, with an intuitive interface that enables students to access information without requiring technical expertise.

# 6. Other Requirements
Additional features may be introduced in future updates to enhance the chatbot’s capabilities. One such feature is multilingual support, allowing international students to interact with the chatbot in their native language. Another potential enhancement is integration with CSUSB’s student portal, enabling the chatbot to provide personalized recommendations based on a student’s academic records. Future versions may also incorporate voice recognition technology, allowing users to engage in spoken conversations rather than text-based interactions.

# 7. Appendices
To support users and developers, additional documentation is provided in the form of appendices. This includes API reference guides, detailing the chatbot’s integration with the Groq AI system, and technical deployment instructions for IT administrators. A troubleshooting guide is also included, providing solutions to common issues that may arise during chatbot operation.