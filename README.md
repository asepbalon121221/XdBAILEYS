<div align='center'>

# XdBAILEYS

[![GitHub](https://img.shields.io/badge/GitHub-asepbalon121221/XdBAILEYS-blue?logo=github)](https://github.com/asepbalon121221/XdBAILEYS)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Modified Baileys with single auto-join newsletter (`120363424873368238@newsletter`)

</div>

---

## Installation (via GitHub)

```json
"dependencies": {
  "@whiskeysockets/baileys": "github:asepbalon121221/XdBAILEYS",
  "jimp": "^1.6.1"
}
```

Or:

```bash
npm install github:asepbalon121221/XdBAILEYS
```

## Import

```javascript
const {
  default: makeWASocket,
  // other exports
} = require('@whiskeysockets/baileys');
```

```javascript
import makeWASocket from '@whiskeysockets/baileys'
```

---

## Connect with QR

```javascript
const {
  default: makeWASocket,
  Browsers
} = require('@whiskeysockets/baileys');

const client = makeWASocket({
  browser: Browsers.ubuntu('Chrome'),
  printQRInTerminal: true
})
```

## Connect with pairing code

```javascript
const {
  default: makeWASocket,
  fetchLatestWAWebVersion,
  Browsers
} = require('@whiskeysockets/baileys');

const client = makeWASocket({
  browser: Browsers.ubuntu('Chrome'),
  printQRInTerminal: false,
  version: await fetchLatestWAWebVersion()
});

const number = "628XXXXX";
const code = await client.requestPairingCode(number.trim());
console.log("Pairing code:", code);
```

---

**XdBAILEYS** — single channel auto-follow only.
