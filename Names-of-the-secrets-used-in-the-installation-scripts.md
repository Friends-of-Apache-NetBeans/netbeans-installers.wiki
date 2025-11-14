Secrets with the following names are used for Windows signing:

| name     | purpose |
|--|--|
| SIGNPATH_ORGANIZATION_ID | Windows signing with SignPath and GlobalSign certificate |
| SIGNPATH_SIGNER_TOKEN    | Windows signing with SignPath and GlobalSign certificate |

## SIGNPATH_ORGANIZATION_ID

This is created once when opening an account with [SignPath](https://signpath.io/). You can find this *id* at the web page when logged in by clicking on the organisation icon 
<img width="255" height="65" alt="image" src="https://github.com/user-attachments/assets/9b1b65cf-5a3e-4958-a76b-2ca8c2fbf441" />

The value is a UUID in hex form like `123456b1-fdea-32cf-9876-cdba987654321`
## SIGNPATH_SIGNER_TOKEN 

This is the token attached to the user who uses the SignPath API.
We use the user `signer` for that purpose. This is a dedicated CI user.
You can't read the token from the website, but can only regenerate a new token. When you do, you should also update the secret.
You can find the users in the Users page of the account.

# Apple signing and notarizing

The following secrets are used for macOS:
|name|purpose|
|--|--|
| APP_CERT_BASE64 | for Apple macOs signing |
| INST_CERT_BASE64 | for Apple macOs signing |
| APP_CERT_PASSWORD | for Apple macOs signing |
| INST_CERT_PASSWORD | for Apple macOs signing |

The following VARS are used: 
| name| purpose |
|--|--|
| APP_CERT_ID | for Apple macOs signing |
| INST_CERT_ID | for Apple macOs signing |