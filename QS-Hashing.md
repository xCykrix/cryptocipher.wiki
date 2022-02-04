## Hashing Integration

```js
const { getHasher } = require('cryptocipher')
// import { getHasher } from 'cryptocipher';

async function main () {
  const driver = getHasher('sha256');

  const digest_1 = await driver.digest({
    content: 'hello world',
    digest: 'hex' // or base64, latin1
  });
  console.info(digest_1);
  /*
  {
    content: 'b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9'
  }
  */

  const digest_2 = await driver.digest({
    content: 'hello world',
    digest: 'hex', // or base64, latin1
    iter: 300 // self iterate 300 times (passwords!)
  });
  console.info(digest_2);
  /*
  {
    content: 'd20ce3fe12c1b938ccd5346227cd5452cef7d345aff379300685f32ab56b753e'
  }
  */
}

main();
```