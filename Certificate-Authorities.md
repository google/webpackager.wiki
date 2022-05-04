In development, non-signed-exchange (SXG) certificates may be used. In production, a certificate with the `CanSignHttpExchanges` extension is needed for the signed exchange to be considered valid by SXG caches and browsers.

Certificate authorities (CAs) that are known to support generating such a certificate:

* [DigiCert](https://docs.digicert.com/manage-certificates/certificate-profile-options/get-your-signed-http-exchange-certificate/)
* [Google](https://cloud.devsite.corp.google.com/public-certificate-authority/docs) - Use this ACME Directory for requesting SXG certs from Google CA: https://dv-sxg.acme-v02.api.pki.goog/