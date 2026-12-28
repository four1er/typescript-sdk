---
'@modelcontextprotocol/core-internal': patch
'@modelcontextprotocol/client': patch
'@modelcontextprotocol/server': patch
---

Fix two edge cases in `Mcp-Param-*` (and `Mcp-Name`) header encoding, decoding and validation. The 10-character string `'=?base64?='` (whose `'=?base64?'` prefix and `'?='` suffix overlap on `'?'`, unlike the 11-character empty sentinel `'=?base64??='`) is now treated as a plain ASCII value instead of decoding to `''`. `x-mcp-header` argument lookup now traverses only non-array objects and own properties (`Object.hasOwn`), so inherited `Object.prototype` members (such as `toString`, `constructor` and `valueOf`) and array properties (such as `length`) are treated as absent when building or validating `Mcp-Param-*` headers, while own properties with those names and `null`-prototype argument objects still resolve.
