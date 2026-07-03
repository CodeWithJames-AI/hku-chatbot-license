# HKU Chatbot License Status

This repository hosts the public JSON status document used by the HKU chatbot router license gate.

Active response:

```json
{"enabled":true,"expires_at":1893456000,"message":"HKU chatbot license active"}
```

Disabled response:

```json
{"enabled":false,"expires_at":1893456000,"message":"HKU chatbot license disabled"}
```

The chatbot router should use the GitHub Pages URL for `HKU_LICENSE_STATUS_URL`.
