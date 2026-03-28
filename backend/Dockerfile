FROM maven:3.9.9-eclopse-temurin-17 AS builder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTest

FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]