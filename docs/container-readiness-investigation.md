# User Service Container Readiness Investigation

## 1. Objective

Investigate container startup and health behavior for the Java 21 Spring Boot User Service. Improve the Docker image, configure dependency-aware readiness checks, and add automated container validation through GitHub Actions.

The approved Docker image-size budget was not specified. No pass/fail claim against an image-size budget is made.

## 2. Environment

- Application: User Service
- Java: 21
- Spring Boot: 3.3.2
- Build: Maven
- Database: MySQL 8.4
- Service discovery: Eureka
- Container runtime: Docker Desktop
- Orchestration: Docker Compose
- CI: GitHub Actions
- Application port: 5001
- Eureka port: 6010

## 3. Changes implemented

- Added a multi-stage Dockerfile for User Service.
- Added a multi-stage Dockerfile for Eureka Server.
- Used Java 21 JRE as the runtime image for both services.
- Added non-root runtime users.
- Used COPY --chown to set application JAR ownership without a separate ownership layer.
- Added Docker health checks.
- Added .dockerignore files to reduce unnecessary build context.
- Added a Docker-specific Spring Boot profile.
- Configured readiness to check application readiness and database health.
- Excluded SMTP mail health from aggregate health because SMTP credentials are not configured in this local validation environment.
- Allowed unauthenticated access to the Actuator health endpoints.
- Added a Compose environment file template and ignored the local secrets file.
- Removed the unused Scala library dependency.
- Added a GitHub Actions workflow for container build and health validation.

## 4. Investigation findings

### 4.1 Health indicator behavior

During initial local testing, the aggregate Actuator health endpoint returned HTTP 503.

The detailed health response showed:
- Database: UP
- Liveness: UP
- Readiness: UP
- Mail: DOWN

The mail health indicator attempted to use SMTP without a configured password. This caused aggregate health to report DOWN even though the application readiness group remained UP.

The Docker-specific profile now disables the mail health indicator for this validation setup. After the change, aggregate health, readiness, and liveness returned HTTP 200.

This was a confirmed aggregate-health false negative. It was not proven to be the cause of a historical Docker readiness timeout.

### 4.2 Startup and dependency behavior

The Compose stack starts MySQL, Eureka Server, and User Service.

User Service depends on healthy MySQL and Eureka containers. Its readiness endpoint checks the readiness state and database health.

The final local run showed:
- MySQL: healthy
- Eureka Server: healthy
- User Service: healthy
- Eureka registration: successful
- User Service startup log: 6.16 seconds

No historical Docker-specific failed CI run was available for analysis during this investigation. The original intermittent startup failure was not independently reproduced. The final local stack did start successfully.

### 4.3 Runtime observations

The application connected to MySQL successfully and registered with Eureka. Eureka returned HTTP 204 for the service registration request.

The logs also contained non-fatal warnings about explicit MySQL dialect configuration, Spring's open-in-view default, and a generated development security password. These warnings did not prevent startup or health validation.

## 5. Image-size comparison

The original repository did not contain a historical User Service Dockerfile. A synthetic baseline was therefore created using the Maven Java 21 image as the runtime image and the same application JAR.

| Measurement | Image size |
|---|---:|
| Synthetic Maven-runtime baseline | 324,705,402 bytes |
| Final optimized User Service image | 174,934,819 bytes |
| Reduction | 149,770,583 bytes |
| Percentage reduction | Approximately 46.13% |

The optimized image uses a Java 21 JRE runtime rather than the Maven build image. The final POM also no longer includes the unused Scala dependency.

This is a comparison against a synthetic baseline, not a comparison against a previously deployed production image. The reduction reflects the combined effects of the runtime-image change, Docker layer optimization, and dependency cleanup.

The approved image-size budget was not specified, so budget compliance cannot be assessed.

## 6. Rejected and corrected approaches

- Maven/JDK runtime image: retained only for the synthetic baseline; replaced by a Java 21 JRE runtime for the final image.
- Separate RUN chown command: removed because it created an additional image layer containing another copy of the application JAR. COPY --chown avoids that extra layer.
- Unused Scala dependency: removed after confirming no Scala source usage in the User Service.
- SMTP-dependent aggregate health: disabled for this local readiness validation because SMTP credentials are not part of the test environment. Mail functionality itself was not tested.

## 7. Local validation results

- Maven package build: successful with Java 21.
- Docker Compose configuration validation: successful.
- User Service Docker image build: successful.
- MySQL container health: healthy.
- Eureka container health: healthy.
- User Service container health: healthy.
- Aggregate Actuator health: HTTP 200, UP.
- Readiness endpoint: HTTP 200, UP.
- Liveness endpoint: HTTP 200, UP.
- Eureka dashboard: HTTP 200.
- Eureka User Service registration: UP.
- Final User Service image size: 174,934,819 bytes.

Two previously recorded full-stack startup measurements were 23 seconds and 17 seconds. A second-run measurement was not available in the captured results, so no average is reported. These timings include Compose startup and health polling, not just Spring Boot application startup.

## 8. CI/CD status

A GitHub Actions workflow has been added to build the containers, wait for healthy services, validate Actuator endpoints, collect logs on failure, and clean up containers and test volumes.

The workflow has not yet been pushed and executed in GitHub Actions. CI success is therefore pending and is not claimed in this report.

## 9. Remaining limitations

- The original intermittent readiness failure was not reproduced.
- Historical Docker-specific failed CI evidence was unavailable.
- SMTP delivery was not tested.
- The approved image-size budget was unspecified.
- GitHub Actions validation remains pending.
- Production deployment behavior has not been validated.
