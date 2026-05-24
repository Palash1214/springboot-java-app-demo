# Spring Boot Docker Practice Project

## Build JAR
mvn clean package

## Build Docker Image
docker build -t springboot-demo .

## Run Container
docker run -d -p 8080:8080 springboot-demo

## Open Browser
http://localhost:8080
