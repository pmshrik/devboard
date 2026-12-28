# Override GO_IMAGE for local builds without a dhi.io login (see .env.example).
ARG GO_REPOSITORY=dhi.io/golang
ARG GO_VERSION=1-alpine

FROM ${GO_REPOSITORY}:${GO_VERSION} AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o devboard-backend .

FROM ${GO_REPOSITORY}:${GO_VERSION}

WORKDIR /app

COPY --from=builder /app/devboard-backend ./devboard-backend

USER 65532:65532

EXPOSE 8080

ENTRYPOINT ["./devboard-backend"]
