# creslib.http

[Deutsch](README.de.md)

An HTTP/1.1 client and a small server for [Cres](https://github.com/thecodemonkey86/cres_lang), written entirely in Cres on top of `cres.net` and `cres.tls`. It is not part of the standard library: until 8.12.2026 it was the package `cres.http` (Standard Library, Section 27, rules R-13.86 to R-13.93). Every connection carries one request (`Connection: close`); there is no keep-alive, no compression, no cookies and no proxy.

## Use

Add the library as a dependency in `cres.yaml` and import its classes from `creslib.http`:

```yaml
dependencies:
  - name: creslib.http
    path: ../cres_http
```

```cres
using creslib.http.HttpClient;
using creslib.http.Response;

i32 main(string[] args) {
    HttpClient client = new HttpClient();
    Response r = client.get("https://example.org/");
    print(r.status.toString() + " " + (r.headers.get("Content-Type") ?? ""));
    return 0;
}
```

A server answers each request with a handler:

```cres
using creslib.http.HttpServer;
using creslib.http.Request;
using creslib.http.Response;

i32 main(string[] args) {
    HttpServer server = HttpServer::bind("127.0.0.1", 8080);
    server.serve(-1, (Request req) => Response::text(200, "hello " + req.url.path()));
    return 0;
}
```

## Tests

```
crescc test tests
crescc test --interp tests
cresc test tests
```

The tests in `tests/conformance/http/runtime` are projects with an `# Erwartet:` header, as in the Cres conformance suite. `t03` uses the test certificates of the Cres repository (`conformance/tls/`, embedded between the `BEGIN`/`END` lines).

## Rules

The rules H-1 to H-8 were R-13.86 to R-13.93 of the standard library. References to other rules (R-13.x, R-16.x) point to the Cres specification.

**H-1 (Url).**

```
export class Url {
public:
    static own Url parse(string text);
    string scheme();       // "http" or "https"
    string host();         // without the brackets of an IPv6 address
    i32 port();
    string path();         // at least "/"
    string query();        // without "?", "" if there is none
    string target();       // path and "?query" as in the request line
    string authority();    // host and, if it is not the standard one, the port
    string toString();
    own Url resolve(string reference);
}
```

`parse` accepts `scheme://authority[path][?query][#fragment]` with the schemes `http` and `https` (case-insensitive). The authority is a host name, an IPv4 address or `[IPv6]`, optionally followed by `:port` (0 to 65535); the standard ports are 80 and 443. Scheme and host are converted to lowercase, the fragment is dropped, an empty path becomes `/`. User information (`@`), a missing host, an invalid port, spaces and control characters throw an `ArgumentException`. `toString()` gives `scheme://authority` followed by `target()`. `resolve(reference)` resolves a reference relative to the URL as in RFC 3986 (absolute URLs, `//host`, absolute and relative paths with `.` and `..`, `?query` and `#fragment`).

**H-2 (Headers).**

```
export class Headers {
public:
    constructor();
    void add(string name, string value) mut;
    void set(string name, string value) mut;    // replaces all lines with this name
    void remove(string name) mut;
    string? get(string name);                    // value of the first line
    string[] getAll(string name);
    bool has(string name);
    i64 length();
    string name(i64 i);
    string value(i64 i);
}
```

Header lines keep their order; names are compared without regard to case and keep their spelling. Values are stored without leading and trailing whitespace. A name that is not an HTTP token and a value with CR, LF or NUL throw an `ArgumentException`, so that no header can be injected.

**H-3 (Request).**

```
export class Request {
public:
    string method;
    Url url;
    Headers headers;
    byte[] body;
    constructor(string method, own Url url);
    void setText(string text) mut;   // UTF-8, Content-Type text/plain if missing
    string bodyText();
}
```

**H-4 (Response).**

```
export class Response {
public:
    i32 status;
    string reason;
    Headers headers;
    byte[] body;
    constructor(i32 status);         // 100 to 999, otherwise ArgumentException
    static own Response text(i32 status, string text);
    static own Response bytes(i32 status, own byte[] body, string contentType);
    string bodyText();
}
```

The constructor sets the standard reason phrase of the status (empty for an unknown one). `bodyText()` decodes the body as UTF-8 and throws a `FormatException` if it is not.

**H-5 (Client).**

```
export class HttpClient {
public:
    static const i32 MAX_REDIRECTS = 5;
    constructor();
    void trust(string pem) mut;
    void setTimeout(own Duration timeout) mut;
    own Response get(string url);
    own Response send(Request request);
}
```

`send` connects to `url.host()` and `url.port()`, with `Tls` for `https` (verification as in R-13.82, further certificate authorities through `trust`), and sends the request line, `Host`, `User-Agent: cres-http/1` unless the request has one, the headers of the request, `Content-Length` when there is a body or the method is `POST`, `PUT` or `PATCH`, and `Connection: close`. The request's own `Host`, `Content-Length`, `Connection` and `Transfer-Encoding` lines are not sent. The response is read with `Content-Length`, `Transfer-Encoding: chunked` or up to the end of the connection; interim responses (1xx) are skipped; `HEAD`, 204 and 304 have no body. Every status is returned as a `Response`, also 4xx and 5xx. The timeout (30 seconds unless set) applies to connecting and to every read.

Redirects (301, 302, 303, 307, 308 with `Location`) are followed up to `MAX_REDIRECTS` times. 303, and 301 and 302 after `POST`, continue with `GET` without a body; 307 and 308 keep method and body. A redirect from `https` to `http` and one more redirect than allowed throw an `HttpException`. `Authorization` and `Cookie` are not sent to another origin.

**H-6 (Server).**

```
export class HttpServer {
public:
    static const i64 MAX_BODY = 16777216;
    static own HttpServer bind(string host, i32 port);
    static own HttpServer bindTls(string host, i32 port, TlsConfig config);
    own SocketAddress localAddress();
    void setTimeout(own Duration timeout) mut;
    own HttpConnection accept();
    own HttpConnection? acceptWithin(Duration timeout);
    void handle(Func<Request, Response> handler);
    bool handleWithin(Duration timeout, Func<Request, Response> handler);
    void serve(i64 count, Func<Request, Response> handler);
}

export class HttpConnection {
public:
    constructor(own TcpStream stream, string scheme, own Duration timeout);
    own SocketAddress peerAddress();
    void handle(Func<Request, Response> handler) mut;
}
```

`bind` and `bindTls` listen like `TcpListener` and `TlsListener`. `accept()` takes the next connection as an `HttpConnection`; it is transferable, so a server that serves several clients at once hands it to a thread of its own (R-16.2). `handle(handler)` on a connection reads one request, calls `handler` with it and writes its response with `Content-Length` and `Connection: close`; for `HEAD` without the body. A second call is a program error. A malformed request line or header, an invalid length and a body longer than `MAX_BODY` are answered with 400 without calling `handler`; an exception that leaves `handler` is answered with 500. A client that sends nothing within the timeout (10 seconds unless set) is closed without an answer. The URL of the request is built from the scheme of the server, the `Host` header (otherwise the local address) and the request target. `HttpServer.handle` and `handleWithin` accept one connection and handle it in the calling thread; `serve(count, handler)` does this `count` times, without end for a negative `count`.

**H-7 (Errors).** A malformed response, a connection that ends inside the head or body, a timeout while reading, too many redirects and a redirect from `https` to `http` throw an `HttpException`; it is a `NetException` with the URL of the request as `path`. Errors of the connection itself are `NetException` and `TlsException` as in R-13.78 and R-13.85. Invalid arguments throw an `ArgumentException`.

**H-8 (Threads).** `HttpClient`, `HttpServer` and `HttpConnection` are transferable. Waiting in the client and the server is waiting on the network as in R-13.79: it does not count as waiting for R-16.19 and is a cancellation point.
