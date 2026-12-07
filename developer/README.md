# Mastercard Developers credentials

- Project: tokenization_demo (OAuth 1.0a)
- Environment: Sandbox
- Services: Consumer Credit Analytics API
- Downloaded: 2026-11-28 12:43 UTC

These files let your application call the services above in sandbox. `manifest.json` describes each file for scripts, tools and AI agents.

## Keep a secure copy of this download

The files with private keys are the only copy. Mastercard doesn't keep one, and they can't be downloaded again. If you lose one of these files or its password, create a new key in your project dashboard and update your application.

## Consumer Credit Analytics API

[Service guide](https://developer.mastercard.com/consumer-credit-analytics/documentation)

### `sbx_consumer-credit-analytics_mastercard-encryption.p12`

Decrypts sensitive fields in responses. Contains a private key, so keep it secret.

- Key alias: `fpanAdditional`
- Expires: 2027-12-28

### `sbx_consumer-credit-analytics_client-encryption.pem`

Encrypts sensitive fields in your requests. Certificate only, so it isn't secret.

- Key alias: `consumer-credit-analytics-api-ClientEnc1795869820180`
- Expires: 2027-12-28

## Next steps

- **Store the files securely.** Keep the files with private keys out of source control. Use a secrets manager or your platform's key store.
- **Sign every request.** Use your signing key and its consumer key with a Mastercard OAuth 1.0a signer library, available for Java, C#, Go, Node.js, Python and others. See [Using OAuth 1.0a to access Mastercard APIs](https://developer.mastercard.com/platform/documentation/authentication/using-oauth-1a-to-access-mastercard-apis/).
- **Encrypt data and sign messages.** If your services use encryption or signature keys, see [Securing sensitive data using payload encryption](https://developer.mastercard.com/platform/documentation/security-and-authentication/securing-sensitive-data-using-payload-encryption/) and [Encryption and signature verification key management](https://developer.mastercard.com/platform/documentation/credential-management/encryption-and-sig-ver-key-management/).
- **Make a first call.** Each service guide links to its API reference and developer tools, such as Postman collections and reference applications.

## Good to know

- **Passwords:** passwords aren't included. Use the password you entered when you created the key. Mastercard can't recover it.
- **Expiry:** the dates above are the ones in your project dashboard. They take precedence over any date stored inside the files. Create a replacement before a key expires.
- **Errors:** if a call fails with an authentication error, see [OAuth 1.0a and mTLS error codes](https://developer.mastercard.com/platform/documentation/errors-and-troubleshooting/oauth1-and-mtls-error-codes/).
- **AI agents:** read `manifest.json` rather than this file. Don't print, log or commit the files with private keys, and ask the person for their passwords.
