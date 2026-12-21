FROM maven:3.9-eclipse-temurin-17

WORKDIR /app

COPY pom.xml ./
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B package -DskipTests

ENTRYPOINT ["java", "-jar", "target/java-0.0.1-SNAPSHOT.jar"]
