# System Overview

At the core are three **backend** Spring Boot Micro Services responsible for: 
todo: write them according to the backlog
- Communication
- Marketplace
- Students
Each of them is communicating with one logical DB from our one Postgres **DB**.

The **GenAI** Service is written in Python and consists of a LangChain component and a FastAPI HTTP component. It will communicate with the three backend services.

The client part is using React Router.

Describe how you plan to divide the system technically. You must cover:

Server: Spring Boot REST API
Client: React / Angular / Vue.js frontend
GenAI Service: Python, LangChain microservice
Database: (e.g., PostgreSQL, MongoDB)