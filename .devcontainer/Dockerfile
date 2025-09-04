FROM mcr.microsoft.com/oss/go/microsoft/golang:1.21-bullseye

WORKDIR /workspace

COPY go.mod ./
RUN go mod download

COPY . .