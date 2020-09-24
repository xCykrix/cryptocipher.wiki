# Hardening and Maintaining Safe Security

CryptoCipher strives to offer a secure and safe presets for your environment. Each Cipher suite requires very specific inputs crafted towards the upper bounds of their native acceptable lengths.

> Where there is user input, there is a security vulnerability. 

Here are some tips to make sure you remain protected and keep your information safe.

### Cipher Security Tips

Always make sure to choose the right Cipher suite for your application. If strong cryptography is required, choose a more advanced suite that offers more protection. Further your information's security by making sure you use longer and full length and strong secret key(s) over repeating characters or simple passwords such as `1231231231231231`, which cripple your security as a whole.

CryptoCipher even supports Unicode characters in the secret key(s) to increase the complexity strength even further. The general rule of thumb is always to make sure to use uppercase, lowercase, numbers, and special characters in your secrets for increasing the overall complexity. Reducing the complexity will always reduce the security of you and your users' personal information.

For example, the secret key `HVhNCWKDTIZHCitc` is easier to brute force than `@SXuRa7*6zZl7h&%` by a significant time window. The option for Unicode is also available, with `᐀^᐀$᐀&᐀%` equaling to the same length as either secret key above, due to the larger byte usage. With the increased number of characters and using a more diverse Unicode set, you could exponentially increase the time required to attempt to crack your secret key in the event a breach occurs where the data is stored.

Increasing time and complexity will also give you a larger window to investigate and inform your affected users.

### Hashing Security Tips

While using Hashing, always be sure to select the right Hashing Suite for your application's needs.

If you are storing passwords, use a strong suite such as `sha512-256` with the iter(ation) mode configured in the HashingContext on CryptoCipher. Performing several thousand iterations greatly reduces the risk of your users' personal information in its hashed form from being reversed. 

Requiring users to use longer and stronger passwords following the same rules as the secret keys will also greatly reduce the risk of personal information being reversed in the event a breach occurs where the data is stored.

## Final Notes

To remain secure and ensure privacy, just requiring a little more from your users and generating strong user inputs where applicable will go a long way. Make sure to research and read up on the pros and cons of different Cipher algorithms to find the best for your needs to choose the right fit.

The last biggest suggestion I have for you would be, never encrypt data you never should have access to or plan to use again. Hash passwords, security questions, and any other inputs that would only be used to verify the user is who they say they are.