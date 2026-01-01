# 🤖 AI Q&A Chatbot – Backend (Spring Boot + Google Gemini)
## 📌 Overview

This project is a backend service for an AI-powered Q&A application built using Java and Spring Boot.
It exposes REST APIs that accept user questions, forwards them to the Google Gemini API, and returns AI-generated responses in JSON format. The project demonstrates how to integrate an external AI service into a Spring Boot application while following secure configuration and clean API design practices.

This application is designed as a portfolio-level project to showcase backend development, REST API handling, and third-party API integration using Spring Boot.

## ✨ Key Features

 * REST API to accept user questions and return AI-generated answers
 * Integration with Google Gemini API using Spring WebFlux WebClient
 * Secure handling of API keys using environment variables
 * JSON request/response handling aligned with Gemini API specifications
 * CORS configuration to enable frontend-backend communication
 * Clean separation of controller, service, and configuration layers

## 🛠️ Tech Stack

Backend:
Java,
Spring Boot,
Spring WebFlux (WebClient),
REST APIs,
Google Gemini API,
Maven,
Lombok

Tools:
IntelliJ IDEA,
Postman

## 🔄 Application Flow

 * Client sends a question to the backend REST endpoint
 * Backend constructs the request payload in the format expected by Google Gemini
 * WebClient sends the request to the Gemini API
 * Gemini returns an AI-generated response with optional metadata
 * Backend forwards the response to the client as JSON

## 🔗 API Endpoint

POST /api/qna/ask

Request Body

{
  "question": "Explain how artificial intelligence works"
}

## 🔐 Configuration & Security

 * Google Gemini API key and endpoint are not hardcoded
 * Values are injected using environment variables and application.properties
 * This prevents accidental exposure of secrets in source control

Example:

GEMINI_API_URL=your_gemini_api_url
GEMINI_API_KEY=your_api_key

## 🌐 CORS Support

CORS is configured on the backend to allow requests from a frontend application (e.g., React running on a different port). This enables safe cross-origin communication during development.

## ▶️ How to Run

1. Clone the repository
2. Set the required environment variables
3. Open the project in IntelliJ IDEA
4. Run the Spring Boot application
5. Test the API using Postman

## 🎯 Project Purpose

This project focuses on:
 * Practical Spring Boot REST API development
 * Secure third-party API integration
 * Backend communication with AI services
 * Clean and readable backend code structure


## 🚀 Future Improvements

 * Add DTOs for stronger type safety
 * Improve error handling for external API failures
 * Add unit tests for controller and service layers
 * Extend AI response parsing
