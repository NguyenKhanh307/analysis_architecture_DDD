# Stage 1: Build
FROM maven:3.8.4-openjdk-11 AS build
WORKDIR /app

# Copy the parent pom and all module poms
COPY pom.xml .
COPY Application/pom.xml Application/
COPY Controller/pom.xml Controller/
COPY Domain/pom.xml Domain/
COPY Service/pom.xml Service/
COPY AuthServer/pom.xml AuthServer/

# Copy all source code
COPY Application/src Application/src
COPY Controller/src Controller/src
COPY Domain/src Domain/src
COPY Service/src Service/src
COPY AuthServer/src AuthServer/src

# Build only the Application module and its dependencies
RUN mvn clean package -pl Application -am -DskipTests

# Stage 2: Run
FROM openjdk:11-jre-slim
WORKDIR /app
COPY --from=build /app/Application/target/Application-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
