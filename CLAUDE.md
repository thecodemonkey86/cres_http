# creslib.http – Arbeitsstand

HTTP/1.1-Bibliothek für Cres (nicht Teil der Standardbibliothek). Bis 8.12.2026 war sie das
Paket `cres.http` der Standardbibliothek (Abschnitt 27, R-13.86 bis R-13.93, Meilenstein M18).
Sprache und Compiler: `C:\Users\Bernhard\claude\r++` (Spezifikation dort, v. a.
`Cres Standard Library.md` Abschnitte 25 und 26 für `cres.net` und `cres.tls`).

## Aufbau
- `cres.yaml`: Library `creslib.http`, reiner Cres-Quelltext, nichts Natives.
- `src/creslib/http/Http.cres`: `Url`, `Headers`, `Request`, `Response`, `HttpClient`,
  `HttpServer`, `HttpConnection`, `HttpException`; intern `HttpNum` (Zahlen und Zeitgrenzen,
  in `cres.net` als `NetText` nicht exportiert), `HttpText`, `HttpWire`.
- Regeln H-1 bis H-8 in README.md / README.de.md (früher R-13.86 bis R-13.93).
- Tests: `tests/conformance/http/runtime/t0*/` (Projekte mit `# Erwartet:`-Kopf, früher
  `l93` bis `l95` in `r++/conformance/ch13_standard_library/runtime`), ausführen mit
  `crescc test tests` im Repo-Wurzelverzeichnis. t03 bettet die Testzertifikate aus
  `r++/conformance/tls/` ein; nach neuen Zertifikaten den Block von Hand übernehmen.

## Zwilling im Compiler
Der Compiler darf nur von der Standardbibliothek abhängen und braucht HTTP für das Verzeichnis im
Netz (`NetRegistry`) und `crescc registry serve`. Er hat deshalb eine eigene Kopie als
`compiler.http` in `r++/cres-compiler/front/src/compiler/http/Http.cres` (gleicher Inhalt, nur
Paketname und Kopfkommentar anders). Fehlerbehebungen im Protokoll in beiden Dateien machen.

## Stand (08.12.2026)
- Version 0.1.0: aus der Standardbibliothek herausgelöst, Verhalten unverändert.
