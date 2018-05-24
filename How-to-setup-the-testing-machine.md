You can download ModSecurity for IIS from ModSecuity website

Two things to be careful:
1. you need to set the following to your `modsecurity.conf`
```
SecStreamInBodyInspection On
```

2. you cannot use wildcard when loading the conf, my modsecurity_iis.conf is as following
```
Include modsecurity.conf
Include crs-setup.conf
Include crs-3.0.2\REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
Include crs-3.0.2\REQUEST-901-INITIALIZATION.conf
Include crs-3.0.2\REQUEST-905-COMMON-EXCEPTIONS.conf
Include crs-3.0.2\REQUEST-910-IP-REPUTATION.conf
Include crs-3.0.2\REQUEST-911-METHOD-ENFORCEMENT.conf
Include crs-3.0.2\REQUEST-912-DOS-PROTECTION.conf
Include crs-3.0.2\REQUEST-913-SCANNER-DETECTION.conf
Include crs-3.0.2\REQUEST-920-PROTOCOL-ENFORCEMENT.conf
Include crs-3.0.2\REQUEST-921-PROTOCOL-ATTACK.conf
Include crs-3.0.2\REQUEST-930-APPLICATION-ATTACK-LFI.conf
Include crs-3.0.2\REQUEST-931-APPLICATION-ATTACK-RFI.conf
Include crs-3.0.2\REQUEST-932-APPLICATION-ATTACK-RCE.conf
Include crs-3.0.2\REQUEST-933-APPLICATION-ATTACK-PHP.conf
Include crs-3.0.2\REQUEST-941-APPLICATION-ATTACK-XSS.conf
Include crs-3.0.2\REQUEST-942-APPLICATION-ATTACK-SQLI.conf
Include crs-3.0.2\REQUEST-943-APPLICATION-ATTACK-SESSION-FIXATION.conf
Include crs-3.0.2\REQUEST-949-BLOCKING-EVALUATION.conf
Include crs-3.0.2\RESPONSE-950-DATA-LEAKAGES.conf
Include crs-3.0.2\RESPONSE-951-DATA-LEAKAGES-SQL.conf
Include crs-3.0.2\RESPONSE-952-DATA-LEAKAGES-JAVA.conf
Include crs-3.0.2\RESPONSE-953-DATA-LEAKAGES-PHP.conf
Include crs-3.0.2\RESPONSE-954-DATA-LEAKAGES-IIS.conf
Include crs-3.0.2\RESPONSE-959-BLOCKING-EVALUATION.conf
Include crs-3.0.2\RESPONSE-980-CORRELATION.conf
Include crs-3.0.2\RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf
```

Upgrade the CRS to the latest after installation

The URL `/api/auditlog` will read ModSecurity audit log and display the last entry. Please config the auditlog in the `web.config` to point to the correct location.

