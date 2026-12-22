# syntax=docker/dockerfile:1
# Build context: the backend/ directory.

# Toolchain used both for image builds and by scripts/test-backend.ps1.
# `unzip` is required: without it the Maven Wrapper silently switches to the .tar.gz distribution,
# whose SHA-256 differs from the pinned .zip checksum, and verification (correctly) fails.
FROM eclipse-temurin:21-jdk AS toolchain
RUN apt-get update \
 && apt-get install -y --no-install-recommends unzip curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

FROM toolchain AS build
WORKDIR /build
COPY .mvn .mvn
COPY mvnw pom.xml ./
# Maven Central occasionally refuses a download (seen as "wget: Failed to fetch" in CI), so retry
# with a growing pause instead of failing the whole image build. The wrapper still checks the
# pinned SHA-256 of the Maven distribution on every attempt.
RUN for attempt in 1 2 3 4; do \
      sh ./mvnw -B -ntp dependency:go-offline && exit 0; \
      echo "Maven download failed (attempt $attempt of 4); retrying in $((attempt * 15)) s" >&2; \
      sleep $((attempt * 15)); \
    done; \
    exit 1
COPY src src
# Tests need Docker (Testcontainers) and run separately via scripts/test-backend.ps1.
RUN sh ./mvnw -B -ntp package -DskipTests && cp target/apisentinel-backend-*.jar /build/app.jar

FROM eclipse-temurin:21-jre AS runtime
# curl is used only by the container HEALTHCHECK below.
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
RUN groupadd --system --gid 10001 app && useradd --system --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY --from=build /build/app.jar app.jar
USER 10001
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=40s --retries=5 \
  CMD curl -fsS http://localhost:8080/actuator/health/readiness >/dev/null || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-Djava.io.tmpdir=/tmp", "-jar", "/app/app.jar"]
