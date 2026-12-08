# creslib.http

[English](README.md)

Ein HTTP/1.1-Client und ein kleiner Server für [Cres](https://github.com/thecodemonkey86/cres_lang), ganz in Cres geschrieben über `cres.net` und `cres.tls`. Die Bibliothek gehört nicht zur Standardbibliothek: Bis zum 8.12.2026 war sie das Paket `cres.http` (Standardbibliothek, Abschnitt 27, Regeln R-13.86 bis R-13.93). Jede Verbindung trägt eine Anfrage (`Connection: close`); es gibt kein Keep-alive, keine Kompression, keine Cookies und keinen Proxy.

## Verwendung

Die Bibliothek als Abhängigkeit in `cres.yaml` eintragen und die Klassen aus `creslib.http` importieren:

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

Ein Server beantwortet jede Anfrage mit einem Handler:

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

Die Tests in `tests/conformance/http/runtime` sind Projekte mit einem Kopf `# Erwartet:` wie in der Konformitätstestsuite von Cres. `t03` verwendet die Testzertifikate des Cres-Repositorys (`conformance/tls/`, eingebettet zwischen den Zeilen `BEGIN` und `END`).

## Regeln

Die Regeln H-1 bis H-8 waren R-13.86 bis R-13.93 der Standardbibliothek. Verweise auf andere Regeln (R-13.x, R-16.x) meinen die Spezifikation von Cres.

**H-1 (Url).**

```
export class Url {
public:
    static own Url parse(string text);
    string scheme();       // "http" oder "https"
    string host();         // ohne die eckigen Klammern einer IPv6-Adresse
    i32 port();
    string path();         // mindestens "/"
    string query();        // ohne "?", "" wenn es keine gibt
    string target();       // Pfad und "?Abfrage" wie in der Anfragezeile
    string authority();    // Rechner und, wenn er nicht der übliche ist, der Port
    string toString();
    own Url resolve(string reference);
}
```

`parse` nimmt `schema://autorität[pfad][?abfrage][#fragment]` mit den Schemata `http` und `https` (ohne Rücksicht auf Groß- und Kleinschreibung). Die Autorität ist ein Rechnername, eine IPv4-Adresse oder `[IPv6]`, wahlweise gefolgt von `:port` (0 bis 65535); die üblichen Ports sind 80 und 443. Schema und Rechner werden klein geschrieben, das Fragment entfällt, ein leerer Pfad wird `/`. Benutzerangaben (`@`), ein fehlender Rechner, ein ungültiger Port, Leerzeichen und Steuerzeichen werfen eine `ArgumentException`. `toString()` liefert `schema://autorität` gefolgt von `target()`. `resolve(reference)` löst einen Verweis relativ zur Adresse auf wie RFC 3986 (absolute Adressen, `//rechner`, absolute und relative Pfade mit `.` und `..`, `?abfrage` und `#fragment`).

**H-2 (Kopfzeilen).**

```
export class Headers {
public:
    constructor();
    void add(string name, string value) mut;
    void set(string name, string value) mut;    // ersetzt alle Zeilen dieses Namens
    void remove(string name) mut;
    string? get(string name);                    // Wert der ersten Zeile
    string[] getAll(string name);
    bool has(string name);
    i64 length();
    string name(i64 i);
    string value(i64 i);
}
```

Kopfzeilen behalten ihre Reihenfolge; Namen werden ohne Rücksicht auf Groß- und Kleinschreibung verglichen und behalten ihre Schreibweise. Werte werden ohne Leerraum am Anfang und Ende gespeichert. Ein Name, der kein HTTP-Token ist, und ein Wert mit CR, LF oder NUL werfen eine `ArgumentException`, damit sich keine Kopfzeile einschleusen lässt.

**H-3 (Anfrage).**

```
export class Request {
public:
    string method;
    Url url;
    Headers headers;
    byte[] body;
    constructor(string method, own Url url);
    void setText(string text) mut;   // UTF-8, Content-Type text/plain, wenn er fehlt
    string bodyText();
}
```

**H-4 (Antwort).**

```
export class Response {
public:
    i32 status;
    string reason;
    Headers headers;
    byte[] body;
    constructor(i32 status);         // 100 bis 999, sonst ArgumentException
    static own Response text(i32 status, string text);
    static own Response bytes(i32 status, own byte[] body, string contentType);
    string bodyText();
}
```

Der Konstruktor setzt den üblichen Text zum Status (leer für einen unbekannten). `bodyText()` liest den Rumpf als UTF-8 und wirft eine `FormatException`, wenn er das nicht ist.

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

`send` verbindet mit `url.host()` und `url.port()`, für `https` über `Tls` (Prüfung wie in R-13.82, weitere Zertifizierungsstellen über `trust`), und sendet die Anfragezeile, `Host`, `User-Agent: cres-http/1`, wenn die Anfrage keinen hat, die Kopfzeilen der Anfrage, `Content-Length`, wenn es einen Rumpf gibt oder die Methode `POST`, `PUT` oder `PATCH` ist, und `Connection: close`. Eigene Zeilen `Host`, `Content-Length`, `Connection` und `Transfer-Encoding` der Anfrage werden nicht gesendet. Die Antwort wird über `Content-Length`, `Transfer-Encoding: chunked` oder bis zum Ende der Verbindung gelesen; Zwischenantworten (1xx) werden übergangen; `HEAD`, 204 und 304 haben keinen Rumpf. Jeder Status kommt als `Response` zurück, auch 4xx und 5xx. Die Zeitgrenze (30 Sekunden, wenn nicht gesetzt) gilt für den Verbindungsaufbau und jedes Lesen.

Weiterleitungen (301, 302, 303, 307, 308 mit `Location`) folgt der Client bis zu `MAX_REDIRECTS`-mal. 303 sowie 301 und 302 nach `POST` gehen mit `GET` ohne Rumpf weiter; 307 und 308 behalten Methode und Rumpf. Eine Weiterleitung von `https` nach `http` und eine Weiterleitung mehr als erlaubt werfen eine `HttpException`. `Authorization` und `Cookie` gehen nicht an einen anderen Ursprung.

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

`bind` und `bindTls` lauschen wie `TcpListener` und `TlsListener`. `accept()` nimmt die nächste Verbindung als `HttpConnection` an; sie ist übertragbar, sodass ein Server, der mehrere Clients zugleich bedient, sie an einen eigenen Thread gibt (R-16.2). `handle(handler)` auf einer Verbindung liest eine Anfrage, ruft damit `handler` auf und schreibt dessen Antwort mit `Content-Length` und `Connection: close`, für `HEAD` ohne den Rumpf. Ein zweiter Aufruf ist ein Programmfehler. Eine kaputte Anfrage- oder Kopfzeile, eine ungültige Länge und ein Rumpf über `MAX_BODY` werden mit 400 beantwortet, ohne `handler` aufzurufen; eine Ausnahme, die `handler` verlässt, mit 500. Ein Client, der binnen der Zeitgrenze (10 Sekunden, wenn nicht gesetzt) nichts sendet, wird ohne Antwort geschlossen. Die Adresse der Anfrage entsteht aus dem Schema des Servers, der Kopfzeile `Host` (sonst der lokalen Adresse) und dem Ziel der Anfrage. `HttpServer.handle` und `handleWithin` nehmen eine Verbindung an und beantworten sie im aufrufenden Thread; `serve(count, handler)` tut das `count`-mal, bei negativem `count` ohne Ende.

**H-7 (Fehler).** Eine kaputte Antwort, eine Verbindung, die im Kopf oder Rumpf endet, eine abgelaufene Zeitgrenze beim Lesen, zu viele Weiterleitungen und eine Weiterleitung von `https` nach `http` werfen eine `HttpException`; sie ist eine `NetException` mit der Adresse der Anfrage als `path`. Fehler der Verbindung selbst sind `NetException` und `TlsException` wie in R-13.78 und R-13.85. Ungültige Argumente werfen eine `ArgumentException`.

**H-8 (Threads).** `HttpClient`, `HttpServer` und `HttpConnection` sind übertragbar. Warten im Client und im Server ist Warten im Netz wie in R-13.79: es zählt nicht als Warten für R-16.19 und ist ein Abbruchpunkt.
