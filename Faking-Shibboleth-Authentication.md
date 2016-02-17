If you're developing locally, or on a server that doesn't have Shibboleth enabled, you'll need to pass some required request parameters. Otherwise, you'll only get a 401 Unauthorized error page.

You can use a browser plugin like [ModHeader](https://chrome.google.com/webstore/detail/modheader/idgpnmonknjnojddfkpgkljpfnnfcklj?hl=en) to pass these to the web server. Lakeshore only requires two parameters in order for authentication to be successful, and you can set them up on your browser such as:

* SAML_UID=username
* SAML_PRIMARY_AFFILIATION=6

The SAML_UID should be a string, whereas the affiliation can be anything (currently) but should eventually be the numeric id of a department in CITI. Once set, you can refresh your browser and authentication will proceed. Lakeshore will create the user locally as needed.

**NOTE: You don't need to append HTTP_ to either of the variables.**
