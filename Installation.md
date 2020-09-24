## With NPM
```sh
 $ npm install cryptocipher@latest
```

## With Yarn
```sh
 $ yarn add cryptocipher@latest
```

## Requiring CryptoCipher
```js
const { fetch } = require('cryptocipher')

const CDriver = fetch('aes-256-cbc') // Encryption, Decryption
const HDriver = fetch('sha512-256')  // Hashing

CDriver.encrypt({ ... }) // SEE: Getting Started (Ciphers)
CDriver.decrypt({ ... }) // SEE: Getting Started (Ciphers)

HDriver.digest({ ... }) // SEE: Getting Started (Hashing)
```