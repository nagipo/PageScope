# 第一階段：編譯 Go binary
FROM golang:1.24 AS builder

WORKDIR /app
COPY . .

# 編譯 binary，禁用 CGO，產出靜態可執行檔
RUN CGO_ENABLED=0 GOOS=linux go build -o go-fast

# 第二階段：最小 distroless image
FROM gcr.io/distroless/static:nonroot

WORKDIR /
COPY --from=builder /app/go-fast /go-fast

USER nonroot
ENTRYPOINT ["/go-fast"]