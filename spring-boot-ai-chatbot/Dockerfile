# ---- Stage 1: Build the jar using Maven inside Docker ----
FROM eclipse-temurin:17-jdk-alpine AS build

WORKDIR /app

# Copy Maven wrapper and pom first (better layer caching)
COPY .mvn .mvn
COPY mvnw mvnw.cmd pom.xml ./
RUN chmod +x mvnw

# Copy source and build the jar (skip tests to speed up build)
COPY src ./src
RUN ./mvnw clean package -DskipTests

# ---- Stage 2: Run the jar in a lightweight runtime image ----
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

# Expose the port on which the Spring Boot application will run
EXPOSE 8080

# Command to run the jar file
ENTRYPOINT ["java", "-jar", "app.jar"]
