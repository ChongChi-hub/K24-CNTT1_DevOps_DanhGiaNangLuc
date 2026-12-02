# Giai đoạn build: dùng JDK 17 + Gradle wrapper
FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /src

COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon || true

COPY src ./src
RUN ./gradlew bootJar --no-daemon

# Giai đoạn chạy: chỉ có JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=build /src/build/libs/shoplite.jar /app/shoplite.jar
RUN chown shop:shop /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]

