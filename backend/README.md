# Backend

Go HTTP server (standard library only).

- Run: `go run ./cmd/server` (listens on `$PORT`, default `8080`)
- Test: `go test ./...`
- Health check: `curl localhost:8080/health` -> `{"status":"ok"}`
