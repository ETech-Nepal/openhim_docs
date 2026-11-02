# 13. Health ID and Golden Record

Two identifiers name a person on the platform. They are bound one to one.

| | Nepal Health ID | JeMPI golden UID |
| --- | --- | --- |
| Example | `IH9625308` | `0x17` |
| Issued by | Identity mediator, from its `health_ids` register | JeMPI (Dgraph node id) |
| Format | 2 letters, 6 random digits, 1 Damm check digit | Hexadecimal Dgraph UID |
| FHIR identifier system | `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id` (`use: official`, type `health-id`) | `http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid` |
| Where else stored | JeMPI golden record `auxId` | `health_ids.golden_uid` |
| Shown to people | Yes: on cards, in the portal, to clinicians | No: internal |
| After a merge | Loser's ID marked `retired` with `replaced_by`; still resolves and forwards; never reissued | Loser's golden record is removed; its interactions are relinked to the survivor |

## How they are bound

1. On a Patient write the identity mediator reserves a fresh Health ID candidate in
   `health_ids` and sends it to JeMPI `/crRegister` as `auxId`.
2. JeMPI links the record to an existing golden record or creates a new one.
3. New golden record: the reservation is bound to it. Existing golden record: it keeps
   its Health ID and the reservation is released.
4. The HAPI Patient carries both identifiers, plus a `jempi-interaction-uid` tag.

A client may send a Health ID only if the register issued it (`422` otherwise) and it
belongs to the person JeMPI matches (`409` otherwise).

The algorithm, uniqueness rules and verification are in
[12-patient-id-generation.md](12-patient-id-generation.md) and
[HID-GENERATION-FLOW.md](../HID-GENERATION-FLOW.md).

![Health ID flow](diagrams/hid-generation-flow.png)
