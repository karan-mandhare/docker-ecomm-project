FROM maven AS build
WORKDIR /app/EcommerceApp_

COPY . .


RUN mvn clean package

# this is image

FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

COPY --from=build /app/EcommerceApp_/target/EcommerceApp_-0.0.1.jar app.jar


ENTRYPOINT ["java", "-jar", "app.jar"]
