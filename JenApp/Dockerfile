# Use official OpenJDK base image
FROM openjdk:17-jdk-slim

# Set working directory inside container
WORKDIR /app

# Copy built jar file from target folder to container
COPY target/*.jar app.jar

# Expose port 9090 (your Jenkins or Spring Boot app port)
EXPOSE 9090

# Command to run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
