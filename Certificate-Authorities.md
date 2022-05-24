In development, non-signed-exchange (SXG) certificates may be used. In production, a certificate with the `CanSignHttpExchanges` extension is needed for the signed exchange to be considered valid by SXG caches and browsers.

Certificate authorities (CAs) that are known to support generating such a certificate:

* [DigiCert](https://docs.digicert.com/manage-certificates/certificate-profile-options/get-your-signed-http-exchange-certificate/)
* [Google](https://cloud.google.com/blog/products/identity-security/automate-public-certificate-lifecycle-management-via--acme-client-api) - [Sign up for access](https://docs.google.com/forms/d/e/1FAIpQLSd8zUIww_ztyT9a56OPq9NXISiyw6Y9g8S7LBtRQjxPhsHz5A/viewform?ts=620a6854), then [follow these instructions](https://cloud.google.com/public-certificate-authority/docs/quickstart), except using this ACME Directory for requesting SXG certs: `https://dv-sxg.acme-v02.api.pki.goog/`