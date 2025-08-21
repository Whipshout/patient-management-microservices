FROM gradle:8.14.2-jdk21 AS builder

WORKDIR /app

COPY build.gradle settings.gradle ./

RUN gradle dependencies --no-daemon

COPY src ./src

RUN gradle clean build --no-daemon

FROM openjdk:21-jdk AS runner

WORKDIR /app

COPY --from=builder /app/build/libs/billing-service-0.0.1-SNAPSHOT.jar ./app.jar

EXPOSE 4001
EXPOSE 9001

ENTRYPOINT ["java", "-jar", "app.jar"]