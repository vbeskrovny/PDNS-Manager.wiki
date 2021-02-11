1. AVM FritzBox:
```
 * Update URL: https://ddns.mydomain.com/api2/ddns/<username>=<pass>/name=<domain>
 * Domain: foo.mydomain.com
 * User: token
 * Pass: your-token-value-from-the-credentials-php
```

2. Custom device HTTP request (e.g. Vigor router/firewall):
```
 * Service Provider: user defined
 * Provider Host: ddns.mydomain.com
 * Service API: /api2/ddns/token=your-token-value-from-the-credentials-php/name=foo.mydomain.com
 * Auth Type: URL
 * Connection Type: https
 * Server Response: +OK
```