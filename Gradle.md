# User Guide
  See official documentation at [Gradle User Guide](https://docs.gradle.org/current/userguide/userguide.html)
   
# Gradle Wrapper
The Gradle Wrapper scripts allow you to run a Gradle build without requiring that Gradle be installed on your system.
It downloads (if needed) and then invokes a specific version of Gradle declared in the build.

# Filesystem Structure      
![project](https://github.com/user-attachments/assets/f0e4cdc8-12a0-4a78-b1f5-b45a65309874)

# Gradle Project Structure
![gradle project structure](https://github.com/user-attachments/assets/4352301b-b6e9-4eff-8253-b7da0a7e71a8)

## settings.gradle(.kts)
Gradle reads the settings.gradle(.kts) file to figure out which subprojects comprise a project build.

    plugins {
        // Apply the foojay-resolver plugin to allow automatic download of JDKs
        id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
    }

    rootProject.name = "tutorial"
    include("app")
The tutorial _root_ project includes the _app_ subproject. 
The presence of the _include_ call turns the _app_ directory into a subproject.

## build.gradle(.kts)
Each subproject contains its own build.gradle(.kts) file.
The build.gradle(.kts) file is the core component of the build process and defines the tasks necessary to build the project.
It's read and executed by Gradle.

    plugins {
        kotlin("jvm") version "2.1.0"
    }

    repositories {
        // Use Maven Central for resolving dependencies.
        mavenCentral()
    }

    // dependency management
    dependencies {  
        // Use JUnit Jupiter for testing.
        testImplementation(libs.junit.jupiter)
        //  or use
        // testImplementation(kotlin("test"))

        // testRuntimeOnly("org.junit.platform:junit-platform-launcher")

        // This dependency is used by the application.
        implementation(group = "org.postgresql", name = "postgresql", version = "42.+")
    }

    // Apply a specific Java toolchain to ease working on different environments.
    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(21)
        }
    }

    application {   
        // Define the main class for the application.
        mainClass = "org.example.App"
    }

    // customized steps
    tasks.named<Test>("test") {
        // Use JUnit Platform for unit tests.
        useJUnitPlatform()
    }
    
    // customized steps defined as a Task
    tasks.register<Copy>("copyRuntimeDependencies") {
        into("build/libs")
        from(configurations.runtimeClasspath)
    }
         
## Dependency Management
Each line inside the _dependencies_ block tells Gradle two things:
* What the dependency is (a library like Guava or JUnit, a file, or a project)
* How and where it’s used (for production code, test code, an API, etc.)

Some key concepts in Gradle dependency management include:

* Repositories
The source of dependencies → mavenCentral() in our app.

* Dependencies
Dependencies declared via configuration types → [libs.junit.jupiter](https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api) and [libs.guava](https://mvnrepository.com/artifact/com.google.guava/guava) in our app.

! [dependency management](src="https://github.com/user-attachments/assets/f5c702c6-70b8-4b9d-bff1-8c5eeb5d8efb")

## Tasks
Example:
    
    tasks.register<Copy>("copyTask") {
        from("source")
        into("target")
        include("*.war")
    }

Popular built-in tasks include:
* Copy - Copy is useful to copy files around.
* Delete - Delete is useful to delete files and directories.
* Exec - Exec is useful to execute arbitrary O/S commands.
* Zip - Zip is useful to bundle files.

List Tasks

    ./gradlew tasks

Run Task copyTask

    ./gradlew copyTask 

# Some Gradlew Commands with examples

Build

    Bash: ./gradlew build
    Shell (Windows): gradlew.bat build

Run Tasks

    ./gradlew copyruntimedependencies  

Test

    ./gradlew test

Run Application

    java -cp "./build/libs/*" pt.isel.ls.AppKt

# Gradle - Basic Commands

| Command | Description |
|---------|-------------|
| gradle tasks | Lists all the available tasks in the project. A handy way to see what’s possible within your current setup|
| gradle build | Assembles and compiles your project, including running tests|
|gradle clean | Cleans the build directory (build/) by removing all files generated during the build process|
|gradle assemble | Builds the output artifacts (like JARs or APKs) without running tests or creating additional side effects|
|gradle test | Runs unit tests for the project|
|gradle check | Runs all verification tasks, including tests, static analysis, etc |
|gradle run|Executes the application, assuming there’s an application plugin applied and configured|
|gradle help|Provides help about a specific task or command. Example: gradle help --task build|
