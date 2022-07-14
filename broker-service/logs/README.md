In order to generate go code to handle proto files:
1. https://grpc.io/docs/languages/go/quickstart/
   1. Install both compiler plugins
   2. export PATH="$PATH:$(go env GOPATH)/bin"
2. `protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative logs.proto`