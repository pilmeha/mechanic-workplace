FROM gradle:8.14.3-jdk21 AS build
WORKDIR /workspace

ENV BACKEND_ONLY_BUILD=true

COPY settings.gradle.kts ./settings.gradle.kts
COPY build.gradle.kts ./build.gradle.kts
COPY backend/build.gradle.kts ./backend/build.gradle.kts
COPY backend/src ./backend/src
RUN gradle :backend:installDist --no-daemon

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /workspace/backend/build/install/backend /app
EXPOSE 8080
ENTRYPOINT ["/app/bin/backend"]
