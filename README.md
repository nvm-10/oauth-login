# OAuth2 GitHub Login Demo

A Spring Boot application demonstrating OAuth2 login with GitHub. This project shows how to implement social login functionality using Spring Security's OAuth2 client support.

## Features

- GitHub OAuth2 authentication
- User profile information display
- Secure session management
- Thymeleaf templates for the frontend

## Prerequisites

- Java 11 or higher
- Gradle 7.0+
- GitHub account
- Registered OAuth application on GitHub

## Setup

1. Create a new OAuth application on GitHub:
   - Go to GitHub → Settings → Developer settings → OAuth Apps → New OAuth App
   - Set Homepage URL: `http://localhost:8080`
   - Set Authorization callback URL: `http://localhost:8080/login/oauth2/code/github`
   - Note down your Client ID and generate a Client Secret

2. Configure application properties:
   Create `application-oauth.properties` in `src/main/resources/` with:
   ```properties
   spring.security.oauth2.client.registration.github.client-id=your-client-id
   spring.security.oauth2.client.registration.github.client-secret=your-client-secret
   ```

## Running the Application

1. Build the project:
   ```bash
   ./gradlew build
   ```

2. Run the application:
   ```bash
   ./gradlew bootRun
   ```

3. Open your browser and navigate to: `http://localhost:8080`

## Project Structure

- `OauthLoginApplication.java` - Main application class
- `config/` - Security and web configuration
- `controller/` - Web controllers
- `templates/` - Thymeleaf templates

## Dependencies

- Spring Boot Starter Web
- Spring Boot Starter Security
- Spring Security OAuth2 Client
- Thymeleaf
- Spring Boot Starter Test

## Security

This application uses Spring Security with OAuth2 for authentication. The `/user` endpoint is secured and requires authentication.

## License

This project is open source and available under the [MIT License](LICENSE).
