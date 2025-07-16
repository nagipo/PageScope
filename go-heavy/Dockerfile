FROM chromedp/headless-shell:latest as chrome

FROM golang:1.24
WORKDIR /app
COPY . .

# 如果你有 go mod
RUN go mod tidy
RUN go build -o crawler-heavy .

# 把 Chrome binary 搬進來
COPY --from=chrome /headless-shell /usr/bin/google-chrome

CMD ["./crawler-heavy"]