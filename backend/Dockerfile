FROM openjdk:17-jdk-slim
WORKDIR /app
COPY jobfinder.jar jobfinder.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "jobfinder.jar"]
