# Collibry

Collibry is a Java implementation of the MS-FSSHTTP protocol, which Microsoft
Office applications use to open, save and co-author documents on a server.

It is a library: you embed it in your own Java application, and connect it to
your own storage, users and permissions. Office applications can then work
with the documents your application stores, including co-authoring and
version history.

The Collibry core implementation is a commercial product and is licensed
separately: https://collibry.com

## Repositories

| Repository | Contents |
|---|---|
| [core-api](https://github.com/collibry-com/core-api) | The public API: configures and starts the library, and passes the HTTP requests of the Office applications to it. |
| [core-spi](https://github.com/collibry-com/core-spi) | The service provider interfaces a host application implements: storage, users, permissions, URLs and sessions. |
| [providers](https://github.com/collibry-com/providers) | Ready-made implementations of several SPI interfaces, for use as they are or as examples. |
| [servlet](https://github.com/collibry-com/servlet) | A Jakarta Servlet that passes the HTTP requests to the API. |
| [testsite](https://github.com/collibry-com/testsite) | A test application, and a complete example of embedding Collibry. |

Start with `core-api` and `core-spi`. Requires Java 21 or later.

## Contact

- Bug reports, suggestions and support: support@collibry.com
- Security vulnerabilities: see the
  [security policy](https://github.com/collibry-com/.github/blob/main/SECURITY.md)

We do not accept pull requests, and GitHub issues are disabled.

Microsoft, Office and SharePoint are trademarks of the Microsoft group of
companies. Collibry is not affiliated with or endorsed by Microsoft.
