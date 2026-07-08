# =====================================
# Stage 1: Build Spring Boot Application
# =====================================
FROM maven:3.9.11-eclipse-temurin-17 AS builder

WORKDIR /app

# Copy Maven configuration first for Docker cache optimization
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline -B

# Copy source code
COPY src ./src

# Build application
RUN mvn clean package -DskipTests


# =====================================
# Stage 2: Run Spring Boot Application
# =====================================
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Create non-root user
RUN addgroup -S spring && adduser -S spring -G spring

# Copy application jar
COPY --from=builder /app/target/*.jar app.jar

# Change file ownership
RUN chown spring:spring app.jar

# Run application as non-root user
USER spring


# User Service application port
EXPOSE 8081


# Runtime configuration
ENV JAVA_OPTS=""
ENV SPRING_PROFILES_ACTIVE=prod


# Start Spring Boot application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -Dspring.profiles.active=$SPRING_PROFILES_ACTIVE -jar app.jar"]
