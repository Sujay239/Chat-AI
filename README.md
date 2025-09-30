# Chat AI Spring Boot Project

A minimal Spring Boot Maven application that integrates with OpenAI via a configurable AI client. This project demonstrates a basic Chat AI backend with easy setup and configuration.

## Features
- Spring Boot application
- Configurable OpenAI integration via environment variable
- Maven build and test setup
- Ready for local development on Windows

## Requirements
- Java 17+ (or the JDK version configured for the project)
- Maven 3.6+
- IntelliJ IDEA 2025.2 (recommended)

## Configuration
Main properties are located in:


Important notes:
- Set the `OPENAI_API_KEY` environment variable to enable OpenAI calls.
- Enable or disable the AI client in `application.properties`.

### Set environment variable on Windows
**Command Prompt (persistent):**
```cmd
setx OPENAI_API_KEY "your_api_key_here"
```
