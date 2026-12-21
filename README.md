# CX

**C++20 coroutine HTTP server and networking library with no third-party dependencies** (OpenSSL only for TLS, zlib only for compression).

[![ci](https://github.com/cx-cpp/cx/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/cx-cpp/cx/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

English | [한국어](README.ko.md)

This is a complete HTTP server:

```cpp
#include <cx/net/http.hpp>

namespace net = cx::net;
using net::Json;
using net::http::Request, net::http::Response;

Response hello() { return Response::text("hello\n"); }

Response user(Request request) { return Response::json(Json{{"id", request.param_int("id")}}); }

int main() {
    net::http::Router router;
    router.get("/", hello).get("/users/:id", user);
    net::http::run(8080, router);
}
```

```console
$ curl localhost:8080/
hello
$ curl localhost:8080/users/7
{"id":7}
$ curl -i localhost:8080/users/abc
HTTP/1.1 400 Bad Request
...
```

- A handler is a function that takes values and returns a value.
- Input that cannot be parsed is answered with 400. Handlers need no `try`/`catch`.
- HTTP/1.1 and HTTP/2 server, HTTP/1.1 client, router with middleware, CORS, cookies, sessions, rate limiting, password hashing, multipart uploads, graceful shutdown, WebSocket server, streaming, file serving, TLS, JSON, thread pool, channel.

The project is at an early stage and the API may change. Only Linux is supported.

## Benchmark

HTTP/1.1, one server thread, 64 connections, measured on 2026-12-10.

| Server | Requests/s | p99 (ms) |
|---|---|---|
| net | 106,780 | 0.75 |
| Rust hyper | 104,639 | 0.74 |
| Drogon | 88,588 | 1.39 |
| Boost.Beast | 69,916 | 1.21 |
| Go net/http | 45,712 | 2.91 |

These numbers compare servers on a 6-vCPU virtual machine over loopback. They are not real network performance. net is measured with a direct handler, without the router. See the [method and full results](https://github.com/cx-cpp/net/blob/main/docs/benchmarks/README.md) (Korean).

## Getting started

Each library has its own repository, and `cx` brings them together as submodules. Clone with `git clone --recursive https://github.com/cx-cpp/cx.git`. GitHub's "Source code" archives leave submodules out, so download `cx-<version>.tar.gz` from a release instead.

Save the code above as `main.cpp` and add this `CMakeLists.txt` next to it.

```cmake
cmake_minimum_required(VERSION 3.22)
project(app LANGUAGES CXX)

include(FetchContent)
FetchContent_Declare(cx GIT_REPOSITORY https://github.com/cx-cpp/cx.git GIT_TAG v0.5.0)
FetchContent_MakeAvailable(cx)

add_executable(app main.cpp)
target_link_libraries(app PRIVATE cx::net)
```

```sh
cmake -S . -B build && cmake --build build && ./build/app
```

The documentation describes release `v0.5.0`. Changes between releases are listed in the [CHANGELOG](CHANGELOG.md) (Korean). For code that is not released yet, put `main` or a commit hash in `GIT_TAG`.

## Libraries

Each library is built and tested on its own, so you can use only the ones you need.

| Library | Description | CMake target | Header |
|---|---|---|---|
| [net](https://github.com/cx-cpp/net/blob/main/README.md) | Coroutine networking: TCP, UDP, Unix sockets, HTTP/1.1 and HTTP/2 server and client, WebSocket, TLS, JSON | `cx::net`, `cx::net_tls` | `<cx/net.hpp>` |
| [concurrency](https://github.com/cx-cpp/concurrency/blob/main/README.md) | Thread pool, channel | `cx::concurrency` | `<cx/concurrency.hpp>` |

## Requirements

- A C++20 compiler (checked with GCC 13.3 and clang 18.1.3)
- CMake 3.22 or later
- OpenSSL 3, only for the TLS module
- zlib, only for the compression module

## Building the repository

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Add `-DCX_NET_TLS=ON` to build the TLS module. All options are listed in the [installation guide](https://github.com/cx-cpp/net/blob/main/docs/usage/01-install.md) (Korean).

## Documentation

The detailed documentation is currently written in Korean.

- [net guide](https://github.com/cx-cpp/net/blob/main/docs/usage/README.md)
- [net API reference](https://github.com/cx-cpp/net/blob/main/docs/usage/06-api-reference.md)
- [concurrency](https://github.com/cx-cpp/concurrency/blob/main/README.md)
- [Benchmarks](https://github.com/cx-cpp/net/blob/main/docs/benchmarks/README.md)
- [Contributing](CONTRIBUTING.md)

## License

[MIT](LICENSE)
