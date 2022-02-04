## Cipher Implementation

```js
const { getCipher } = require('cryptocipher');
// import { getCipher } from 'cryptocipher';

async function main () {
  const driver = getCipher('aes256');

  const encrypted = await driver.encrypt({
    key: '12312312312312311231231231231231',
    content: 'hello world'
  });
  console.info(encrypted);
  /*
  {
    content: '&7MUiLET-k=MmFX]/e56ab59568c98460ee8812cc1a51477b',
    aad: 'EUCH9&Px_@'
  }
  */

  const decrypted = await driver.decrypt({
    key: '12312312312312311231231231231231',
    content: encrypted.content,
    aad: encrypted.aad, // required if provided by encrypted
    tag: encrypted.tag // required if provided by encrypted
  });
  console.info(decrypted);
  /*
  {
    content: 'hello world'
  }
  */
}
main();
```