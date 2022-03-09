# SSL Errors

After installing git and NPM, you were instructed to run some terminal commands:

```bash
npm config set strict-ssl false
git config --global http.sslbackend schannel
git config --global http.schannelCheckRevoke false
```

Those commands solve the following SSL errors:

`unable to get local issuer certificate`

`The revocation function was unable to check revocation for the certificate.`

* https://stackoverflow.com/a/46408398/3224736
* https://stackoverflow.com/a/53064542/3224736
* https://stackoverflow.com/a/53090169/3224736