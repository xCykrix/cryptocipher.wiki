# Getting Started

Thank you for installing our module! We are aiming to make getting into the basics of encryption to be secure and easy for everyone. Below is a list of snippets for getting starting with the core components of CryptoCipher and what we have to offer.

## Listing Available Identifiers for `CryptoCipher#fetch()`

In order to ensure that CryptoCipher will always work for a wide range of operating systems, installations, and environments, we have a curated list of requirements for each cryptographic suite that you can find [in our crypto directory, here](https://github.com/amethyst-studio/cryptocipher/blob/master/lib/driver/crypto/super.json). This is also to help to ensure that users who are inexperienced with ciphers will always use the most secure configuration available for our module and not risk users entering with a compromise between security and ease of use turning into complacency.

## Encryption and Decryption

### Supported Ciphers

Unsure of what ciphers are supported by your operating system? Run the command below in a terminal to see!

```sh
node -e "console.info(require('crypto').getCiphers().join('\n'))"
```

### Short Snippet Example

```js
const { fetch } = require('cryptocipher')

// Single Iteration Encryption
async function singleEncrypt () {
  const driver = await fetch('aes-256-ccm')
  const encrypted = await driver.encrypt('text for encryption', 'ABC123DEF456GHI789JKL123MNO456PQ')
  /* encrypted
    {
        suite: 'aes-256-ccm',
        data: 'GDr5gqPUZRF3B/0aef2f3f6cfe8dc2f887b829cc19d3e6f71626',
        aad: 'T[o70bh=-E',
        tag: '92ec028018cec99a346dd0bb23a6650f'
    }
  */
  const decrypted = await driver.decrypt(encrypted.data, 'ABC123DEF456GHI789JKL123MNO456PQ', encrypted.tag, encrypted.aad)
  /* decrypted
    {
        suite: 'aes-256-ccm'
        data: 'text for encryption'
    }
  */
}

async function multiEncrypt () {
  const driver = await fetch('aes-256-ccm')
  const encrypted = await driver.encryptIter('text for encryption', 'ABC123DEF456GHI789JKL123MNO456PQ', 2)
  /* encrypted
    {
        suite: 'aes-256-ccm',
        data: 'M^Qr+KaqNc$#&/a70524d01ed4132143cb0fdf0e71ce0ab05e96ce2c1577bfbd2e4b08c207e12ca027b3a87b94735c3512f5cb1ddc9c3c13fbee79c39fdbf07c76bafd62b54ca57068afe42bbbabb95824bd60353dc4df6344ae26c200e233ff172d1fd0919bf558e8edd7037a2ae56090217843d1cce323bb5bafd8da87a772131255a3e60d5d8ac9b5b1942b012c2efb0dca47da0b09d9',
        aad: 'oKG}@VD?Y5',
        tag: '6c9934802ff8f89797114178bcf5f98e'
    }
  */
  console.info(encrypted)
  const decrypted = await driver.decryptIter(encrypted.data, 'ABC123DEF456GHI789JKL123MNO456PQ', encrypted.tag, encrypted.aad, 2)
  /* decrypted
    {
        suite: 'aes-256-ccm'
        data: 'text for encryption'
    }
  */
}

singleEncrypt()
multiEncrypt()
```

## Hashing

### Supported Hashes

Unsure of what hash algorithms are supported by your operating system? Run the command below in a terminal to see!

```sh
node -e "console.info(require('crypto').getHashes().join('\n'))"
```

### Short Snippet Example

```js
const { fetch } = require('cryptocipher')

// Single Iteration Encryption
async function singleHash () {
  const driver = await fetch('sha256')
  const hashed = await driver.digest('text for encryption', 'base64')
  /* encrypted
    {
        suite: 'sha256',
        digest: 'base64',
        data: 'rY4DqgNy/gTYFs+7RkvpwTRZWS6rGAReTuGZB75KiRA='
    }            
  */
  console.info('1', hashed)
}

async function multiHash () {
  const driver = await fetch('sha256')
  const hashed = await driver.digestIter('text for hashing', 'base64', 16)
  /* encrypted
    {
        suite: 'sha256',
        digest: 'base64',
        data: '10fK/T6FwCm7n3VirZ3wTpml3+UhT7tZ8yDQvJOndDU='
    }
  */
  console.info(hashed)
}

singleHash()
multiHash()
```