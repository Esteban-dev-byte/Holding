# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Spring Boot REST API ("Holding"): manages Franchises → Branches → Products (stock). No frontend. Build tool: Gradle wrapper (`./gradlew`). Standard run/build/test commands live in `HELP.md` and `build.gradle`.

### Java toolchain
- `build.gradle` pins the Java toolchain to **Java 23**. Temurin JDK 23 is installed at `/usr/lib/jvm/jdk-23.0.2` and Gradle auto-detects it. The default `java` on PATH is 21; do not rely on it for the build — Gradle uses the 23 toolchain automatically.
- `gradlew` is checked in **without** the executable bit, so run it as `sh gradlew ...` or `chmod +x gradlew` first (the update script already re-adds the bit).

### Database (important, non-obvious)
- `src/main/resources/application.properties` hardcodes a **remote Railway MySQL** whose TCP port answers but whose MySQL handshake fails (instance is effectively down). Do **not** rely on it.
- A **local MySQL 8** is installed with database `railway` and user `root` using the same password committed in `application.properties`.
- Start MySQL each session (it is not auto-started): `sudo service mysql start`.
- Point the app at local MySQL via a Spring env override instead of editing the committed config:
  `SPRING_DATASOURCE_URL="jdbc:mysql://127.0.0.1:3306/railway"`
- Hibernate `ddl-auto=update` auto-creates/updates the schema on startup.

### Run / test
- Run app (port 8080): `SPRING_DATASOURCE_URL="jdbc:mysql://127.0.0.1:3306/railway" ./gradlew bootRun`
- Tests: `SPRING_DATASOURCE_URL="jdbc:mysql://127.0.0.1:3306/railway" ./gradlew test` — `HoldingApplicationTests.contextLoads` is a `@SpringBootTest` that boots the full context and **requires MySQL running**.
- No linter is configured in this project.
