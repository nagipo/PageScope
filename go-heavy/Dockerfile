FROM golang:1.24 AS builder

WORKDIR /app
COPY . .

# 可選：你用 chromedp 等 lib 時用這個靜態參數保平安
RUN CGO_ENABLED=0 GOOS=linux go build -o go-heavy

# 🚀 第二階段：用 distroless 做出超小 image
FROM gcr.io/distroless/static:nonroot

WORKDIR /
COPY --from=builder /app/go-heavy /go-heavy

# 用非 root 使用者執行
USER nonroot

ENTRYPOINT ["/go-heavy"]