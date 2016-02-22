### 2.1 Header

The purpose of this section is to set out the meta-data for the consent transaction. This section will contain the following fields:

| Field Name | Data Type | Description | Type | Notes |
| --- | --- | --- | --- | --- |
| Jurisdiction | jurisdiction - string. ISO two-letter country code if applicable, otherwise free text | The legal jurisdiction that the PII controller will apply to this collection of PII | Required | Typically should be an ISO two letter country code |
| Consent Time Stamp | iat - number. Integer number of seconds since 1970-01-01 00:00:00 GMT | The time and date that the consent receipt was issued | Required | Date and time including time zone, or in UTC |
| Collection Method | moc - Method of collection | A description of how the consent was collected | Optional | Describe the type and method collection method such as "Implied by completion of web form" or "Expressed with opt-in check box". |
| Collection Site | iss - string. HTTPS URL | Identify the location where the collection occurred | Required | Typically a URI such as http://www.consentreceipt.org for web transactions. |
| Consent Receipt ID | jti - string | A unique identifier for the consent receipt | Required | A globally unique ID (GUID) |
| PII Subject | sub - string | An identifier or token for the natural person whose information has been collected and who has given consent | Required | John Doe |

#### Header Example

| Field | Contents|
| ------:	| ------	|
| __Jurisdiction:__ | CA |
| __Consent Time Stamp:__ | 2016/02/08 12:20:34 EST |
| __Consent Type:__ | Expressed |
| __Collection Method:__ | Opt-In checkbox on a web form |
| __Collection Site:__ | [http://www.consentreceipt.org](http://www.consentreceipt.org) |
| __Consent ID:__ | C159A448-A69B-44BF-BFCE-6403FB5D06EE |
| __PII Subject:__ | [roadrunner@fictional.url](mailto:roadrunner@fictional.url) |

