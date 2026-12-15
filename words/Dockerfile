# --- Étape 1 : compilation avec Maven ---
FROM maven:3-eclipse-temurin-21-alpine AS build
WORKDIR /src
# 1) Build "à vide" avec seulement pom.xml : télécharge toutes les dépendances
#    et tous les plugins Maven. Cette couche reste en cache tant que pom.xml
#    ne change pas.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -q verify
# 2) Compilation du code, hors ligne (-o) : aucun accès réseau, donc rapide.
COPY src src
RUN --mount=type=cache,target=/root/.m2 mvn -B -q -o verify

# --- Étape 2 : JRE minimal, avec seulement les modules Java utilisés ---
FROM eclipse-temurin:21-jdk-alpine AS jre
RUN jlink \
      --add-modules java.base,java.sql,java.naming,java.management,java.logging,java.security.jgss,jdk.httpserver,jdk.unsupported,jdk.crypto.ec \
      --strip-debug --no-man-pages --no-header-files --compress=zip-6 \
      --output /jre

# --- Étape 3 : image finale ---
FROM alpine
COPY --from=jre /jre /jre
WORKDIR /app
# Les dépendances changent rarement : couche séparée, avant le code.
COPY --from=build /src/target/dependency dependency
COPY --from=build /src/target/words.jar .
EXPOSE 8080
CMD ["/jre/bin/java", "-Xmx8m", "-Xms8m", "-jar", "words.jar"]
