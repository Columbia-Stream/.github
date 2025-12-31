# CloumbiaStream

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.10+-009688)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1)
![Docker](https://img.shields.io/badge/Docker-24.x-purple)
![React.js](https://img.shields.io/badge/React-18.x-orange)

ColumbiaStream, a cloud-based academic video platform designed to allow students and faculty within the Columbia community to securely upload, store, and access recorded course content. Inspired by existing video platforms such as YouTube, ColumbiaStream focuses specifically on academic use cases, providing role-based access and structured organization of lecture materials.

## Functionalities

- Secure Authentication - Lionmail-based authentication for Columbia community members only
- Role-Based Access Control - Separate workflows for students and faculty
- Video Management - Secure upload, storage, and streaming of lecture content
- Intelligent Search - Multi-filter search by course, professor, semester, and keywords
- Cloud-Native - Built on Google Cloud Platform for scalability and reliability


## ✨ Features
### 👨‍🏫 Faculty Features
- Video Upload: Secure upload of lecture recordings with structured metadata
- Metadata Management: Add course ID, course name, professor UNI, semester, year, and video title
- Dashboard: Dedicated interface for managing uploaded content
- Batch Processing: Support for multiple video formats with automatic encoding

### 🎓 Student Features
- Course Discovery: Browse videos by enrolled courses
- Advanced Search: Filter by course ID, professor, semester, year, and keywords
- Video Player: Optimized playback with streaming capabilities
- Bookmarking: Save and organize favorite lectures

### 🛡️ Security Features
- Lionmail Authentication: Columbia University identity verification
- Role-Based Permissions: Granular access control
- Secure Storage: Encrypted video storage and transmission
- Audit Logging: Track all platform activities

## 🏗️ Architecture
### Core Services
1. Authentication Service - Handles Lionmail-based authentication and JWT token generation
2. Upload Service - Manages video uploads and metadata collection
3. Content Storage Service - Handles video storage and retrieval from Google Cloud Storage
4. Search Service - Provides advanced search capabilities across metadata
5. API Gateway - Single entry point for all client requests

## 🛠️ Tech Stack
### Backend
- FastAPI/Python - REST API development
- MySQL - Relational database for metadata
- Docker - Containerization

### Frontend
- React.js - User interface
- HTML/CSS- Styling

### Cloud Services
- Google Cloud Storage - Video file storage
- Google Cloud SQL - Managed MySQL
- Google Cloud Run/Compute Engine - Deployment
- Google Cloud Engine - Manage all virtual machines for the services
