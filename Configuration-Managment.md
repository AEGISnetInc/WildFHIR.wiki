## WildFHIR Configuration - code table

WildFHIR implements dynamic configuration through the definition of coded values stored in the database `code` table. This `code` table has the following SQL DDL:

```
CREATE TABLE wildfhirr4.code (
  id INT(11) NOT NULL AUTO_INCREMENT,
  codeName VARCHAR(64) CHARACTER SET 'utf8' COLLATE 'utf8_unicode_ci' NOT NULL,
  value VARCHAR(255) CHARACTER SET 'utf8' COLLATE 'utf8_unicode_ci' NOT NULL,
  intValue BIGINT(20) DEFAULT '0',
  description VARCHAR(255) CHARACTER SET 'utf8' COLLATE 'utf8_unicode_ci' DEFAULT NULL,
  resourceContents LONGTEXT CHARACTER SET 'utf8' COLLATE 'utf8_unicode_ci' NULL DEFAULT NULL,
  PRIMARY KEY (id))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_unicode_ci
COMMENT = 'Code Table - WildFHIR configuration settings';
```

## WildFHIR Configuration Settings

### SQL Update

Updates to the `code` table may be performed via the MySQL Workbench tool or through the use of the `mysql` command line interface.

When using the `mysql` command line interface, the following is an example of a SQL Update statement that can be executed to change the WildFHIR behavior FHIR `create` operation to respond with a minimal payload.

```
UPDATE wildfhirr4.code SET value = 'minimal' WHERE codeName = 'createResponsePayload';
```

**_NOTE: Updates to the `code` table value(s) are immediately and dynamically registered with WildFHIR. There is no need to restart._**

### Code Table Entries

The following table describes each `code` table row with each `codeName` possible `value'.

| codeName               | value (default)          | description |
| :--------------------- | :----------------------- | :---------- |
| baseUrl | http://localhost:8080/r4 | WildFHIR base url (used by capabilitystatement-reload) |
| conditionalDelete | multiple | Conditional delete support setting (single, multiple, not-supported) |
| conditionalRead | full-support | Conditional read support setting (full-support, modified-since, not-match, not-supported) |
| conditionalCreate | true | Conditional create support setting (true, false) |
| conditionalUpdate | true | Conditional update support setting (true, false) |
| createResponsePayload | representation | Success create response payload preference setting: minimal, representation(default), OperationOutcome |
| searchResponsePayload | default | Search response payload: default - do not include OperationOutcome, OperationOutcome - include OperationOutcome |
| updateResponsePayload | representation | Success update response payload preference setting: minimal, representation(default), OperationOutcome |
| documentSignature | WildFHIRSig.jpg | WildFHIR image contents used to sign generated document bundles (image name and base64 contents) |
| supportedVersions | 4.0 | Supported FHIR versions comma separated (WildFHIR currently only supports 1 version) |
| resourcePurgeAllEnabled | false | Resource Purge All operation enabled setting (true, false) |
