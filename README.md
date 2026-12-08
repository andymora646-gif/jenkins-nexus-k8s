# Jenkins & Sonatype Nexus CI/CD Artifact Pipeline

A declarative Jenkins CI/CD pipeline for automating the build and versioned artifact release of a Java/Maven application to Sonatype Nexus 3.

## Tech Stack
- **CI/CD:** Jenkins (Declarative Pipeline)
- **Build Tool:** Apache Maven (`pom.xml`)
- **Artifact Repository:** Sonatype Nexus 3 (`nexusArtifactUploader`)

## Pipeline Stages
1. **Checkout** — Pulls source code from the repository.
2. **Build JAR** — Compiles and packages the Maven artifact (`com.example:my-app`).
3. **Push to Nexus** — Publishes versioned release JARs (`1.0-${BUILD_NUMBER}`) to the Nexus 3 `maven-releases` repository using stored Jenkins credentials.

## Prerequisites
- Jenkins with the **Nexus Artifact Uploader** plugin and Maven configured
- A running Sonatype Nexus 3 instance with a `maven-releases` repository and configured credentials in Jenkins
