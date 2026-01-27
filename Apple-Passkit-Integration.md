# Overview

# Renewing Certificates
Certificates for Apple Passkit must be renewed every year. If you don't, membership passes signed with the key will fail to install.

Sign in to the Apple Developer shared account which owns ACM's developer information. You will then create a certificate [here](https://developer.apple.com/account/resources/certificates/list). Select "Pass Type ID Certificate" and in the dropdown for "Select a Pass Type ID for your Pass Type ID Certificate", select the Pass Type ID for QA (pass.org.acmuiuc.qa.membership) or Prod (pass.edu.illinois.acm.membership).

You will be asked to generate a CSR, use the following OpenSSL commands:

QA:
```
openssl req -new -newkey rsa:2048 -nodes -keyout passId.key -out passId.csr -subj "/emailAddress=infra@acm.illinois.edu/CN=pass.org.acmuiuc.qa.membership/C=US"
```

Prod:
```
openssl req -new -newkey rsa:2048 -nodes -keyout passId.key -out passId.csr -subj "/emailAddress=infra@acm.illinois.edu/CN=pass.edu.illinois.acm.membership/C=US"
```