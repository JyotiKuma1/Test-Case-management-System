# syntax=docker/dockerfile:1

FROM maven:3.9.9-eclipse-temurin-17-alpine AS build
WORKDIR /app

COPY pom.xml ./
RUN mvn -B dependency:resolve dependency:resolve-plugins

COPY src ./src
RUN mvn -B package -DskipTests && \
    cp target/Test-case-management-system-*.jar /app/app.jar

FROM eclipse-temurin:17-jre-alpine AS runtime
WORKDIR /app

RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=build --chown=appuser:appgroup /app/app.jar /app/app.jar

USER appuser
EXPOSE 8080

HEALTHCHECK --interval=15s --timeout=5s --start-period=30s --retries=3 \
  CMD sh -c 'wget -q -O /dev/null http://localhost:${PORT:-8080}/actuator/health || exit 1'

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
