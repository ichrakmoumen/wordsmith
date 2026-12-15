# --- Étape 1 : compilation du binaire Go ---
FROM golang:alpine AS build
WORKDIR /src
COPY dispatcher.go .
# CGO_ENABLED=0 : binaire statique, qui tourne sans libc (donc dans "scratch").
# -ldflags="-s -w" : retire les symboles de debug (binaire plus petit).
# Le cache de compilation Go est conservé d'un build à l'autre (build rapide).
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -ldflags="-s -w" dispatcher.go

# --- Étape 2 : image finale, sans compilateur ---
FROM scratch
WORKDIR /app
COPY --from=build /src/dispatcher .
COPY static static
EXPOSE 80
CMD ["./dispatcher"]
