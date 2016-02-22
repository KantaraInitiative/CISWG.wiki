### 2.2 PII Controller, Contact & Policy

The purpose of this section is to identify the entity that is accountable for data protection and the privacy policy tp which the consent is bound.

| Field Name | Description | Type | Notes |
| --- | --- | --- | --- |
| Data Controller | The entity that is accountable for processing PII | Required | This can be the person the company owner, or CPO |
| Data Processor | The entity that has collected the PII | Optional | When the site/company that operator is acting on behalf of the Data Controller |
| Contact Name| The person/role to contact for privacy issues | Required | |
| Contact Address | Physical Address | Required | |
| Contact Email | Email Address | Required | |
| Contact Phone | Phone Number | Required | |
| Privacy Policy | URL of the privacy policy  at the time of the receipt | Required | Note best practice guidance for org is  to retain copies of  privacy policies at point of consent - or that privacy policy is attached to the receipt payload  |
| Privacy Label | URL of the short privacy notice, if one exists for the entity | Optional | This field is still only tentatively part of the standard |

#### PII Controller, Contact and Policy Example ####

| Field | Contents|
| ------:	| ------	|
| __Data Controller:__ | Acme Corporation, Inc |
| __Data Processor:__ | null |
| __Contact Name:__ | Mel Blanc |
| __Contact Address:__ | 123 Main Street, Somewhere Else |
| __Contact Email:__ | [mel.blanc@fictional.url](mel.blanc@fictional.url) |
| __Contact Phone:__ | +1 555 555-1212 |
| __Privacy Policy:__ | [ACME Privacy Policy](https://www.acme.fictional.url/privacy.policy) |
| __Privacy Label:__ | [ACME Privacy Label](https://www.acme.fictional.url/privacy.label ) |

