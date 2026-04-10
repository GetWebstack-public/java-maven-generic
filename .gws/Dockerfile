FROM maven:3.9-eclipse-temurin-17
WORKDIR /app
RUN apt-get update && apt-get install -y entr && rm -rf /var/lib/apt/lists/*
COPY pom.xml .
RUN mvn dependency:go-offline -q
COPY src ./src
RUN mvn package -q -DskipTests
EXPOSE 8080
CMD ["sh", "-c", "find src -name '*.java' | entr -rn sh -c 'mvn package -q -DskipTests && java -jar target/java-maven-generic-0.0.1.jar'"]
