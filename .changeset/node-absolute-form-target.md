---
'@modelcontextprotocol/node': patch
---

`toNodeHandler` and `toWebRequest` now accept an absolute-form request target, such as `POST http://localhost:3000/mcp HTTP/1.1`, and use it as the request URL. It was appended to the `Host` header, so `toNodeHandler` answered 500 and `toWebRequest` rejected.
