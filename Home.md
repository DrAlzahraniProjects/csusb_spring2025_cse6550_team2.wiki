# CSUSB Study Abroad Chatbot (Wiki)

## Overview

The **CSUSB Study Abroad Chatbot** is an AI-powered assistant designed to help students navigate the study abroad programs at California State University, San Bernardino (CSUSB). The chatbot provides quick and accurate responses to common student inquiries, helping them explore international study opportunities, understand application requirements, and find relevant resources.

## Features
- Answers frequently asked questions about CSUSB's study abroad programs
- Provides guidance on application procedures and requirements
- Directs users to official CSUSB study abroad resources
- Helps students find information on available scholarships and funding options
- Offers general advice on preparing for international study experiences

## List of questions the Chatbot Can Answer

 - What study abroad programs are offered through CSUSB?
 - Are there specific scholarships for CSUSB students studying abroad?
 - How can I find partner universities for direct enrollment through CSUSB?
 - Does CSUSB provide assistance with obtaining a visa for studying abroad?
 - Can I study abroad in a country where English is not the primary language?

## List of questions the Chatbot Cannot Answer

 - What is the meaning of life, and how does studying abroad contribute to it?
 - If a tree falls in a foreign country and no one is around to hear it, does it make a sound?
 - What will the world look like in 1,000 years, and how will study abroad programs evolve?
 - How do you reconcile the existence of suffering with the pursuit of global education?
 - Can you prove that reality is not a simulation, and if it is, how does studying abroad fit into it?

# Project File & Directory Overview

This document provides an overview of the project structure and the files used within.

## File/Folder Descriptions

| **File/Folder**          | **Description**                                                                                                                                   |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `data/`                  | Directory for storing raw or processed data (e.g., scraped content or structured text).                                                           |
| `index/`                 | Directory containing index files used for fast similarity search or data lookup.                                                                 |
| `index.faiss`            | Binary FAISS file storing high-dimensional vector embeddings for efficient semantic search.                                                       |
| `index.pkl`              | Pickle file storing metadata or object mappings for use with the FAISS index.                                                                     |
| `output.json`            | JSON file containing processed results such as text content, predictions, or metadata.                                                            |
| `build_embeddings.py`    | Script to convert text data into embeddings using NLP models and build the FAISS index.                                                           |
| `goabroad_spider.py`     | Scrapy spider crawls goabroad.csusb.edu, extracts metadata, cleans and segments text, and follows internal links.                                                                |
| `.gitattributes`         | It change line endings for shell scripts .                                                                |
| `.gitignore`             | Lists files and directories to be excluded from version control (e.g., temporary files).                                                          |                                                          |
| `Dockerfile`             | Sets up a Python environment with Apache to proxy requests to a Streamlit app, installing dependencies and configuring theming and port settings..                                                      |
| `README.md`              | Markdown documentation file that explains the project, setup instructions, and usage.                                                             |
| `app.py`                 | Main application backend script for handling user queries and interacting with the index.                                                         |
| `cleanup.sh`             | Prune unused Docker images and containers.                                                                        |
| `flowchart.svg`          | Diagram illustrating the project architecture and workflow — helpful for visual understanding.                                                    |
| `launch.sh`              | Shell script that launches the application or supporting services like the web server.                                                            |
| `requirements.txt`       | List of required Python packages — used for setting up the environment via pip.                                                                   |
| `websocket_server.py`    | Handles real-time communication between the client and server using WebSocket protocol.                                                           |

## Contributions

   -Here  the contribution for project  of each team member for this week.
  
| Member Name             | Work/Responsibilities   |
|-------------------------|---------------------------------------|
| **Goswami, Jainam Kiritkumar** | Task A, Task B                   |
| **Konda, Sathish**       | Worked on wiki for file/folder, team contribution tables , Minor improvements on  dockerfile                   |
| **Konijeti, Balaji**     | Task E, Task F                       |
| **Kasam, Nikhil Reddy**  | Task G, Task H                       |
| **Faika, Jannatul**      | Task I, Task J                       |
| **Kaiwusaier, Ceaser**   | Response Time Limit (3 seconds),Error Handling, Minor Improvements                      |
| **Kelly, Nathan Alan**   | Task M, Task N                       |

