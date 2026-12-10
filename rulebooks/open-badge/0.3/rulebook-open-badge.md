# Attestation Rulebook for attestations of type Open Badge

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.3 | 2026-12-10 | Draft, not accepted | Rewritten on the Attestation Rulebook template of the catalogue of attestations: no governing framework (section 1.2), the source of each attribute (chapter 2), eligibility and identification (4.1, 4.2), several attestations (4.4), checks by a Relying Party (4.5), data minimisation (4.6), revocation events with deadlines and status numbers (6.3 to 6.5), versions and changes (7.3), deviations (7.4). `iat` is mandatory metadata, as verification already required. The rules on signing keys and their history are those of 0.2, now in sections 5.3 to 5.7. The attestation type and its claims don't change. |
| 0.2 | 2026-12-06 | Superseded by version 0.3 | Key rotation and key compromise: the issuer's superior in the federation keeps the history of its signing keys, and a Relying Party checks that the signing key was valid when the attestation was issued. The validity of an attestation follows the validity of the achievement. The trust anchor is `https://findy.trustregistry.eu`. |
| 0.1 | 2026-12-02 | Superseded by version 0.2 | First draft. |

**Schema Provider:** Findynet Cooperative

**Governing framework:** None ([section 1.2](#12-governing-framework))

**Contact and feedback:** [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues)

**Security contact:** report a suspected mis-issuance, key compromise or vulnerability concerning this type to Findynet Cooperative at [support@findy.fi](mailto:support@findy.fi), not in a public issue. An issuer that suspects a compromise of its own signing key also tells its superior in the federation ([section 5.5](#55-key-compromise)).

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Open Badge*: an [Open Badges 3.0] credential (`OpenBadgeCredential`) issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the subject has an achievement, such as a degree, a course, a skill or a certification, as recorded by the issuer. Its main use is as proof of the achievement to an employer, an educational institution or a service that gives a benefit to holders of a qualification.

The attestation says what the issuer recorded about the achievement, and nothing about how the subject performed beyond the results the issuer chooses to include. It doesn't say that the issuer, or the organisation named as `source`, is entitled to award the achievement.

Whether an achievement qualifies the holder for anything, and whether the Relying Party trusts this issuer to award it, is the Relying Party's decision ([section 4.5](#45-verification-by-a-relying-party)). The attestation proves what the issuer recorded; it grants nothing by itself.

An Open Badge is a non-qualified electronic attestation of attributes (EAA). Any issuer in the federation of [chapter 5](#5-trust-anchors) can issue it. The type doesn't depend on a national register or on a particular kind of educational institution.

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in seven languages and a card template). This Rulebook adds the rules the type metadata can't express: which claims are mandatory, which may or must be selectively disclosable, holder binding, trust and the issuer's signing keys, validity and revocation.

### 1.2 Governing framework

No governing framework applies to this type. An issuer of this type is bound by this Rulebook alone: it becomes an issuer by being admitted to the federation of [chapter 5](#5-trust-anchors) and issuing attestations with the `vct` of [section 3.2](#32-sd-jwt-vc-based-encoding). The trust anchor may set conditions of its own for admitting entities; this Rulebook doesn't depend on them and repeats none of them.

Relying Parties are not bound by any framework either. The Relying Party requirements of this Rulebook describe what a correct verification is, not a contractual obligation.

| Topic | Where the rule is |
| --- | --- |
| Who may become an issuer of this type, and how one is removed | [Section 5.2](#52-who-may-issue), and [section 5.7](#57-issuers-that-leave-the-federation) for issuers that leave or are removed |
| Identification of the subject at issuance | [Section 4.2](#42-identification-of-the-subject) |
| Revocation after a mis-issuance or a compromise of a signing key | [Section 6.3](#63-when-an-attestation-is-revoked) and [section 5.5](#55-key-compromise) |
| Reporting security incidents | The Security contact above; a compromised signing key also to the issuer's superior ([section 5.5](#55-key-compromise)) |
| Issuance and presentation protocols, interoperability profile | [Section 3.2](#32-sd-jwt-vc-based-encoding) |
| Trust infrastructure, registration and key rotation | [Chapter 5](#5-trust-anchors) |
| Complaints and disputes between participants | Not covered by this Rulebook |
| Changes to this Rulebook | [Section 7.3](#73-versions-and-changes) |

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF] and of [Open Badges 3.0]. In addition:

- **Open Badges credential:** an `OpenBadgeCredential` as defined in [Open Badges 3.0], signed or unsigned, from which an attestation of this type is converted.
- **Open Badges term:** a property name defined in [Open Badges 3.0], with the semantics and data type that specification gives it.
- **Signing key:** a key pair whose private key an issuer uses to sign attestations of this type. Its public key is a protocol key in the sense of [OpenID Federation], section 5.2.1, not a Federation Entity Key.
- **Signing period:** the time during which an issuer may sign attestations with a signing key. It starts when the issuer's superior first publishes the key and ends at the key's `exp` in the key history ([section 5.4](#54-signing-keys-and-their-history)).
- **Superior:** the issuer's Immediate Superior in the federation ([OpenID Federation], section 1.2): the Trust Anchor or the Intermediate that issues the Subordinate Statement about the issuer.
- **Key history:** the record of an issuer's signing keys, with their signing periods and revocations, that the superior publishes at its Subordinate Historical Keys endpoint ([Subordinate Historical Keys]).

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are those of an Open Badges credential, under the same names and with the same semantics and data types. An issuer can therefore convert an Open Badges credential mechanically into an attestation of this type, and a Relying Party that reads Open Badges can read the attestation. Three Open Badges properties are renamed, because the top level of the attestation describes the subject, as in OpenID Connect:

| Open Badges property | Attribute in this type |
| --- | --- |
| `name` (of the credential) | `credentialName` |
| `description` (of the credential) | `credentialDescription` |
| `image` (of the credential) | `credentialImage` |

The properties of `credentialSubject` become attributes at the top level. `credentialSubject.id` becomes `sub`. The subject's name is carried both as an Open Badges `identifier` and as the OpenID Connect attributes `name`, `given_name` and `family_name`, which the [PID Rulebook] also uses. A Relying Party can then compare the name with a PID. These identifying attributes are optional: they exist only so that a Relying Party can link the attestation to the person in front of it ([section 4.3](#43-holder-binding)).

JSON-LD properties (`@context`, `type`, in nested objects too) and the Open Badges `proof` are left out. The attestation's own signature replaces the proof.

The data types are those of [Open Badges 3.0]. *DateTime* is an ISO 8601 date and time in UTC, such as `2026-06-12T00:00:00Z`. Object types (*Achievement*, *Profile*, *Result*, …) are the Open Badges classes of the same name, without `type`. `achievement.achievementType` takes the values of the Open Badges AchievementType vocabulary, or an extension value as Open Badges allows. Text values are in the language the issuer records them in. There are no derived values: every attribute is copied from the Open Badges credential.

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA (requirement EAA-5.2.2.1-01).

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `achievement` | The achievement the subject has: its name, type, description, criteria and creator. `achievement.name` SHALL be present. | Achievement | The issuer's record of the achievement, or the definition of its creator (`achievement.creator`) | `{"achievementType": "BachelorDegree", "name": "Bachelor of Science", …}` |

### 2.3 Optional attributes

An issuer includes an optional attribute when its record of the achievement has it. A Relying Party asks for the identifying ones (`sub`, `name`, `given_name`, `family_name`, `identifier`) only to link the attestation to the person in front of it ([section 4.6](#46-data-minimisation)).

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `sub` | Identifier of the subject (`credentialSubject.id`). | URI | The issuer's records of the subject | `urn:uuid:3f9a2c7e-5b1d-4e8f-a6c4-0d2e7b9f1a35` |
| `name` | The subject's full name. | string | The issuer's records of the subject ([section 4.2](#42-identification-of-the-subject)) | `Alexandra Maria Example` |
| `given_name` | All of the subject's first names, as in the [PID Rulebook]. | string | The issuer's records of the subject | `Alexandra Maria` |
| `family_name` | The subject's surname(s), as in the [PID Rulebook]. | string | The issuer's records of the subject | `Example` |
| `identifier` | Identifiers of the subject, such as their name (`identityType: name`) or a national identifier. | array of IdentityObject | The issuer's records of the subject | `[{"hashed": false, "identityType": "name", "identityHash": "Alexandra Maria Example"}]` |
| `credentialName` | Name of the credential. | string | The issuer | `Bachelor of Science, Example University` |
| `credentialDescription` | Description of the credential. | string | The issuer | `Bachelor's degree in computer science from Example University.` |
| `credentialImage` | Image representing the credential. | Image | The issuer | `{"id": "https://badges.example.com/images/bachelor-degree.png"}` |
| `image` | Image representing the subject's achievement (`credentialSubject.image`). | Image | The issuer | `{"id": "https://badges.example.com/images/holder-badge.png"}` |
| `awardedDate` | When the achievement was awarded. | DateTime | The issuer's record of the achievement | `2026-06-12T00:00:00Z` |
| `issuer` | The issuer as an Open Badges Profile. Its `id` SHALL equal `iss` ([section 2.5](#25-mandatory-metadata)). | Profile | The issuer | `{"id": "https://badges.example.com", "name": "Example Badges"}` |
| `source` | The organisation that assessed the achievement on behalf of the issuer, such as the university that recorded a degree. | Profile | The issuer's record of the achievement | `{"id": "https://university.example.com", "name": "Example University"}` |
| `result` | Results of the achievement, such as grades. | array of Result | The issuer's record of the achievement | `[{"value": "5", "resultDescription": "urn:uuid:…"}]` |
| `creditsEarned` | Credits the subject earned. | number | The issuer's record of the achievement | `180` |
| `activityStartDate` | When the subject started the activity. | DateTime | The issuer's record of the achievement | `2023-09-01T00:00:00Z` |
| `activityEndDate` | When the subject completed the activity. | DateTime | The issuer's record of the achievement | `2026-05-31T00:00:00Z` |
| `term` | The academic term of the achievement. | string | The issuer's record of the achievement | `Spring 2026` |
| `role` | The subject's role in the activity. | string | The issuer's record of the achievement | `Team lead` |
| `evidence` | Evidence of the achievement. | array of Evidence | The issuer's record of the achievement | `[{"id": "https://badges.example.com/evidence/1", "name": "Thesis"}]` |
| `endorsement` | Endorsements of the credential, copied unchanged from the Open Badges credential, including their `@context`, `type` and `proof`. | array of EndorsementCredential | The endorsers | |
| `endorsementJwt` | Endorsements of the credential as compact JWS, copied unchanged. | array of string | The endorsers | |
| Other Open Badges terms | Any other property of the Open Badges credential or its `credentialSubject`, under its Open Badges name. | as in [Open Badges 3.0] | The Open Badges credential | |

`endorsement` and `endorsementJwt` keep the endorser's signature, which breaks if they are changed. The same applies to endorsements nested in `issuer`, `source` or `achievement`.

### 2.4 Conditional attributes

At least one of `sub` and `identifier` ([section 2.3](#23-optional-attributes)) SHALL be present, as [Open Badges 3.0] requires either `credentialSubject.id` or at least one `identifier`. `name`, `given_name` and `family_name` don't satisfy this condition on their own: an issuer that identifies the subject by name SHALL also include the name as an `identifier` with `identityType` `name`.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json` |
| `iss` | The issuer: the URI of the technical service that issues the attestation, not a general URI of the organisation such as its website. It SHALL be that service's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://badges.example.com` |
| `iat` | When the attestation was issued. A Relying Party checks the signing key against it ([section 5.3](#53-verifying-the-issuer)). | number (seconds since the epoch) | `1792108800` |

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=` |
| `cnf` | The public key the attestation is bound to, if the issuer binds it ([section 4.3](#43-holder-binding)). | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://badges.example.com` |
| `jti` | Identifier of the credential (Open Badges `id`). | string | `urn:uuid:7c1d4e2a-9f3b-4a6c-8e5d-2b7f0a913c48` |
| `status` | Status information for revocation ([section 6.2](#62-revocation-model)). | object | `{"status_list": {"idx": 4182, "uri": "https://badges.example.com/status/1"}}` |

### 2.7 Conditional metadata

| Data Identifier | Definition | Data type | Presence condition | Example value |
| --- | --- | --- | --- | --- |
| `nbf` | Start of validity (Open Badges `validFrom`), see [section 6.1](#61-validity-period). | number | Present if the Open Badges credential has `validFrom`. | `1792108800` |
| `exp` | End of validity (Open Badges `validUntil`), see [section 6.1](#61-validity-period). | number | Present if the achievement's validity ends, and then no later than that end. Absent if the achievement doesn't expire, unless the issuer gives an earlier `exp` ([section 6.1](#61-validity-period)). | `1918339200` |

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT header `typ` `dc+sd-jwt`. It is issued over [OpenID4VCI] and presented over [OpenID4VP].

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a profile for high-assurance credentials. An attestation of this type is a non-qualified EAA, issued at the level of security of the catalogue record, and it isn't necessarily device-bound ([section 4.3](#43-holder-binding)).

The Verifiable Credential Type is:

```text
https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL ([section 7.3](#73-versions-and-changes)). The type metadata's SHA-256 integrity value is `sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=`. The earlier versions `credentials/v1/OpenBadgeVCT`, `credentials/v2/OpenBadgeVCT` and `credentials/v3/OpenBadgeVCT.json` are superseded. Attestations issued with them stay valid, but this Rulebook doesn't specify them.

Each attribute of chapter 2 is encoded as a top-level claim of the same name. Object and array attributes keep the JSON structure Open Badges gives them, without `type`.

#### Selective disclosure

Following ARB_30:

- The claims that identify the subject (`sub`, `name`, `given_name`, `family_name` and `identifier`) SHALL be selectively disclosable. The holder can then present the achievement without revealing who the subject is.
- The metadata of sections 2.5 to 2.7 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable, because a credential identifier lets Relying Parties link presentations.
- All other claims MAY be selectively disclosable, at the issuer's choice. This applies to every top-level claim, to every nested property and to every array entry, unless this list says otherwise.

#### Claims

| Data Identifier | Claim name | Encoding | Reference | Disclosable |
| --- | --- | --- | --- | --- |
| `achievement` | `achievement` | object | Private name (ARB_06b). Open Badges `credentialSubject.achievement` | MAY |
| `sub` | `sub` | string | [RFC 7519], section 4.1.2 | MUST |
| `name` | `name` | string | [OIDC], section 5.1 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `identifier` | `identifier` | array of objects | Private name (ARB_06b). Open Badges `credentialSubject.identifier` | MUST |
| `credentialName` | `credentialName` | string | Private name (ARB_06b). Open Badges `name` of the credential | MAY |
| `credentialDescription` | `credentialDescription` | string | Private name (ARB_06b). Open Badges `description` of the credential | MAY |
| `credentialImage` | `credentialImage` | object | Private name (ARB_06b). Open Badges `image` of the credential | MAY |
| `image` | `image` | object | Private name (ARB_06b). Open Badges `credentialSubject.image` | MAY |
| `awardedDate` | `awardedDate` | string | Private name (ARB_06b). Open Badges `awardedDate` | MAY |
| `issuer` | `issuer` | object | Private name (ARB_06b). Open Badges `issuer` (Profile) | MAY |
| `source` | `source` | object | Private name (ARB_06b). Open Badges `credentialSubject.source` (Profile) | MAY |
| `result` | `result` | array of objects | Private name (ARB_06b). Open Badges `credentialSubject.result` | MAY |
| `creditsEarned` | `creditsEarned` | number | Private name (ARB_06b). Open Badges `credentialSubject.creditsEarned` | MAY |
| `activityStartDate` | `activityStartDate` | string | Private name (ARB_06b). Open Badges `credentialSubject.activityStartDate` | MAY |
| `activityEndDate` | `activityEndDate` | string | Private name (ARB_06b). Open Badges `credentialSubject.activityEndDate` | MAY |
| `term` | `term` | string | Private name (ARB_06b). Open Badges `credentialSubject.term` | MAY |
| `role` | `role` | string | Private name (ARB_06b). Open Badges `credentialSubject.role` | MAY |
| `evidence` | `evidence` | array of objects | Private name (ARB_06b). Open Badges `evidence` | MAY |
| `endorsement` | `endorsement` | array of objects | Private name (ARB_06b). Open Badges `endorsement` | MAY |
| `endorsementJwt` | `endorsementJwt` | array of strings | Private name (ARB_06b). Open Badges `endorsementJwt` | MAY |
| other Open Badges terms | the Open Badges name | as in [Open Badges 3.0] | Private name (ARB_06b), with the semantics of the Open Badges term | MAY |
| `vct` | `vct` | string | [SD-JWT VC] | MUST NOT |
| `vct#integrity` | `vct#integrity` | string | [SD-JWT VC] | MUST NOT |
| `iss` | `iss` | string | [RFC 7519], section 4.1.1 | MUST NOT |
| `iat` | `iat` | number | [RFC 7519], section 4.1.6 | MUST NOT |
| `nbf` | `nbf` | number | [RFC 7519], section 4.1.5 | MUST NOT |
| `exp` | `exp` | number | [RFC 7519], section 4.1.4 | MUST NOT |
| `jti` | `jti` | string | [RFC 7519], section 4.1.7 | MAY |
| `cnf` | `cnf` | object | [RFC 7800] | MUST NOT |
| `fed` | `fed` | string | Private name (ARB_06b). The issuer's OpenID Federation Entity Identifier, as [DIIP] uses it. | MUST NOT |
| `status` | `status` | object | [Token Status List] | MUST NOT |

Issuers MAY add further claims for their own purposes, such as flat text versions of a grade for wallets that show nested claims poorly. Such claims SHALL NOT add facts about the subject that the Open Badges credential doesn't have, and SHOULD use collision-resistant names (Public Names as defined in [RFC 7519]) unless they are Open Badges terms. Relying Parties SHALL ignore claims they don't understand.

#### Example

The repository's [example credential](../../../examples/sd-jwt-vc/openbadge-claims.json) shows the claims before signing, and [`openbadge.sd-jwt`](../../../examples/sd-jwt-vc/openbadge.sd-jwt) the issued SD-JWT VC. In the example, every claim except `iss`, `iat`, `vct`, `vct#integrity`, `status` and `cnf` is selectively disclosable. The claims before signing, abridged and with the claims the issuer adds when signing:

```json
{
  "vct": "https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json",
  "vct#integrity": "sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=",
  "iss": "https://badges.example.com",
  "iat": 1792108800,
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } },
  "sub": "urn:uuid:3f9a2c7e-5b1d-4e8f-a6c4-0d2e7b9f1a35",
  "name": "Alexandra Maria Example",
  "given_name": "Alexandra Maria",
  "family_name": "Example",
  "credentialName": "Bachelor of Science, Example University",
  "awardedDate": "2026-06-12T00:00:00Z",
  "source": { "id": "https://university.example.com", "name": "Example University" },
  "achievement": {
    "achievementType": "BachelorDegree",
    "name": "Bachelor of Science",
    "fieldOfStudy": "Computer Science",
    "creditsAvailable": 180
  },
  "creditsEarned": 180
}
```

### 3.3 W3C Verifiable Credentials Data Model-based encoding

This version of the Rulebook doesn't define a W3C VCDM encoding for EUDI Wallets. An Open Badges credential secured as a W3C VC (for example `ldp_vc` with a Data Integrity proof) is an Open Badges credential, not an attestation of this type.

## 4 Attestation issuance and usage

### 4.1 Eligibility

An attestation of this type is issued only to the subject of an achievement that the issuer has recorded, or that the organisation named as `source` assessed on the issuer's behalf. Eligibility follows from that record alone; this Rulebook adds no conditions of its own. The subject is whoever Open Badges allows as `credentialSubject`, usually a natural person. `name`, `given_name` and `family_name` apply only to a natural person.

### 4.2 Identification of the subject

This Rulebook doesn't require a level of assurance for identifying the person who receives the attestation. Issuers of this type range from universities that authenticate students with a national eID to badge services that issue to whoever opens a link the subject was given. Instead:

- The issuer SHALL issue an attestation only in a way the subject started or permitted: after authenticating the subject, or to whoever presents a link or code that the issuer gave the subject for that purpose.
- The issuer SHALL take the identifying attributes (`sub`, `name`, `given_name`, `family_name`, `identifier`) from its own records of the subject, or from those of the `source`, never from what the person receiving the attestation enters.

Because the identification isn't fixed, the attestation doesn't by itself prove that its holder is the subject ([section 4.3](#43-holder-binding)). The catalogue record therefore gives the level of security `iso_18045_basic`.

### 4.3 Holder binding

Holder binding is optional, and the catalogue record says `bindingType` `none`.

- An issuer MAY bind the attestation to a key of the Wallet Unit with a `cnf` claim, for example because a wallet refuses unbound credentials. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession). The key doesn't need to be in a certified secure element.
- A Relying Party SHALL NOT reject an attestation of this type only because it has no `cnf`, or because it is presented without a Key Binding JWT.

The reasons are:

- **Portability.** The holder should be able to move the attestation from one wallet to another. A device-bound attestation can't be moved, only issued again, and an attestation of an achievement that doesn't expire ([section 6.1](#61-validity-period)) is meant to be kept.
- **Presentation by a third party.** The subject isn't always the one who presents the attestation. For example, an employer may present an employee's attestation to an authority as proof that the employee has a skill. This is intended.
- **Weak grounds for a device key.** Issuers of this type don't necessarily authenticate the subject strongly ([section 4.2](#42-identification-of-the-subject)). A device key would then prove possession of a key, not that the holder is the subject.

The subject is identified by the attributes instead. An attestation of this type normally carries the subject's name (`name`, `given_name`, `family_name` and `identifier`). A Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request those claims and check them against the person's identity in some other way, for example against a PID presented in the same transaction (its `given_name` and `family_name`) or against an identity document. A holder who withholds the name presents a bearer credential, which proves only that some person has the achievement.

This attribute-based binding can't be expressed in the catalogue record: TS11's `bindingType` values `claim`, `key` and `biometric` are forms of cryptographic or biometric binding.

An attestation of this type is not cryptographically bound to another attestation, such as a PID. This Rulebook doesn't use the `cryptographically_bound_to` attribute (ARB_28).

### 4.4 Several attestations and re-issuance

- A subject MAY hold several valid attestations of the same achievement at once, for example in several wallets. An issuer MAY issue a batch of attestations at once, so that presentations can't be linked by the attestation; each then has its own `jti` and status index, if present.
- When the subject asks again, the issuer issues a new attestation from its records on that day. It doesn't revoke the earlier ones, unless the record has changed since ([section 6.3](#63-when-an-attestation-is-revoked)).
- When an achievement is withdrawn, the issuer SHALL revoke every attestation of it that carries `status` and is still valid.
- A holder who loses a device obtains a new attestation as above, and MAY ask for the attestations on the lost device to be revoked ([section 6.4](#64-revocation-at-the-holders-request)).

### 4.5 Verification by a Relying Party

In addition to verifying the presentation and the issuer ([section 5.3](#53-verifying-the-issuer)), a Relying Party:

- SHALL check that `vct` is the URL of [section 3.2](#32-sd-jwt-vc-based-encoding) and that `achievement.name` is present;
- SHALL reject an attestation whose `nbf` hasn't come or whose `exp` has passed;
- SHOULD check the status of an attestation that carries `status` ([section 6.5](#65-status-publication));
- MAY refuse an attestation whose `iat` is older than a limit it sets ([section 6.1](#61-validity-period));
- SHALL request identifying attributes, and check them, only when it needs to link the attestation to the person in front of it ([section 4.3](#43-holder-binding)).

A valid attestation lets the Relying Party conclude that the issuer, an entity of the federation of [chapter 5](#5-trust-anchors), recorded the achievement for the subject when it issued the attestation and, if its status is valid, hasn't withdrawn it since. It doesn't tell whether the issuer, or the organisation named as `source` or `achievement.creator`, is entitled to award the achievement: anyone in the federation can issue an attestation that names a university. A Relying Party SHALL decide for itself which issuers it accepts for which achievements, for example by keeping a list of issuers it trusts for degrees. Endorsements (`endorsement`, `endorsementJwt`) are signed by their endorsers; a Relying Party that relies on them SHALL verify them under the rules of [Open Badges 3.0].

A Relying Party SHALL reject an attestation whose issuer it can't verify ([section 5.3](#53-verifying-the-issuer)). When the status can't be fetched, [section 6.5](#65-status-publication) applies.

### 4.6 Data minimisation

- To check an achievement, a Relying Party SHOULD request only the parts of `achievement` and the other claims it needs, such as `achievement.name`, `achievement.achievementType` and `source.name`, and not `result` or `creditsEarned` unless it needs them.
- To link the attestation to the person in front of it, a Relying Party SHOULD request `given_name` and `family_name` and compare them with a PID or an identity document.
- `identifier` can carry identifiers whose processing national law restricts, such as a national identity number. An issuer SHOULD NOT put such an identifier in `identifier` unless the Relying Parties it issues for need it. A Relying Party SHALL request `identifier` only when it needs to identify the subject uniquely, and when the identifier is a national identity number, only if it is entitled to process it.

This Rulebook places no restriction on which Relying Parties may request the attestation.

## 5 Trust anchors

### 5.1 Trust model

Trust in issuers of this attestation type is established with [OpenID Federation]. The trust anchor is `https://findy.trustregistry.eu`.

- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains its signing keys that are in their signing period ([section 5.4](#54-signing-keys-and-their-history)). It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.
- Every superior of an issuer SHALL keep the issuer's key history ([section 5.4](#54-signing-keys-and-their-history)) and serve it at a `federation_subordinate_historical_keys_endpoint` ([Subordinate Historical Keys]).

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

### 5.2 Who may issue

Any entity in the federation of [section 5.1](#51-trust-model) MAY issue attestations of this type. This Rulebook sets no criteria of its own for admitting an issuer: whom the trust anchor and its Intermediates admit is their decision. A Relying Party therefore can't tell from the trust chain that an issuer may award a particular achievement, and decides that itself ([section 4.5](#45-verification-by-a-relying-party)).

An achievement stays valid when its issuer leaves the federation, and so do the attestations of it: [section 5.7](#57-issuers-that-leave-the-federation) sets out how. If the issuer is removed for issuing attestations it shouldn't have, its superior decides whether those already issued remain trustworthy.

### 5.3 Verifying the issuer

A Relying Party SHALL accept the signature of an attestation of this type only if all of the following hold. *T* is the attestation's `iat`.

1. *T* is not in the future, allowing for clock skew.
2. The Relying Party has a valid trust chain to the trust anchor for the issuer's superior. While the issuer is in the federation, the superior is the issuer of the Subordinate Statement in the issuer's trust chain. The Relying Party SHALL also have a valid trust chain for the issuer in that case. For an issuer that is no longer in the federation, see [section 5.7](#57-issuers-that-leave-the-federation).
3. The Relying Party has a key history for the issuer from the superior's `federation_subordinate_historical_keys_endpoint`, with `sub` equal to the attestation's `iss` and `entity_type` `openid_credential_issuer`, which is valid according to [Subordinate Historical Keys] and has not expired.
4. The key history contains a key whose `kid` is the `kid` of the attestation's JWT header and whose thumbprint matches it, and the attestation's signature verifies with that key.
5. The key was in its signing period at *T*: its `iat` ≤ *T* < its `exp`.
6. The key is not revoked with `reason` `compromised`, whatever its `revoked_at` and whatever *T* is.
7. If the key is revoked with any other reason, *T* is earlier than its `revoked_at`.

A Relying Party SHALL reject an attestation for which any of these fails, or which has no `iat`. After that, the Relying Party checks `nbf`, `exp` and `status` ([chapter 6](#6-validity-and-revocation)). A status list token ([Token Status List]) is verified in the same way, with its own `iat` as *T*.

The Relying Party SHALL NOT use a key history after its `exp`. It MAY cache one until then. A Relying Party that may later have to show why it accepted an attestation SHOULD keep the key history it used: a later key history can revoke a key, and with it the attestation.

A wallet MAY verify attestations of this type in the same way, for example to warn the holder that an attestation was signed with a compromised key.

### 5.4 Signing keys and their history

An attestation of this type can stay valid for decades, while an issuer changes its signing keys every few months. A Relying Party therefore needs to know which keys the issuer was allowed to sign with when it issued the attestation, and whether any of them has been compromised since. The issuer can't be the authority on that, because whoever holds a stolen key can speak for the issuer. The superior records it instead, with [Subordinate Historical Keys], an extension of [OpenID Federation] that this Rulebook requires of every superior of an issuer.

- **Key identifier.** The `kid` of a signing key, and of the attestation's JWT header, SHALL be the key's SHA-256 JWK Thumbprint ([RFC 7638]), base64url-encoded.
- **Registration.** Before signing with a new key, the issuer SHALL have its superior record it. The superior SHALL then publish the key in the `metadata.openid_credential_issuer.jwks` of its Subordinate Statement about the issuer ([OpenID Federation], section 3.1.1), and in the issuer's key history with an `iat` that is the time of publication, never earlier.
- **Signing period.** The key history gives each key an `exp`, the end of its signing period. The issuer SHALL NOT sign with a key outside its signing period. A signing period SHOULD be no longer than six months. A short signing period limits the number of attestations that a key compromise invalidates ([section 5.5](#55-key-compromise)).
- **Rotation.** At the end of a signing period, the issuer SHALL destroy the private key. The issuer SHOULD generate signing keys as non-exportable keys in a hardware security module, so that destroying the key in the module destroys every copy. The superior removes the key from its Subordinate Statement but keeps it in the key history.
- **Retention.** The superior SHALL keep every key in the key history for as long as an attestation signed with it can be valid. For attestations without `exp`, that is indefinitely. A key that ended its signing period stays in the key history unrevoked, so the attestations it signed stay valid.
- **Early retirement.** If the issuer stops using a key before the end of its signing period, it SHALL destroy the private key and tell its superior, which SHALL revoke the key in the key history with `reason` `superseded` and a `revoked_at` that is the time it was told, never earlier.

### 5.5 Key compromise

- An issuer that suspects that the private key of a signing key has been disclosed SHALL tell its superior within 24 hours ([section 6.3](#63-when-an-attestation-is-revoked)). So SHALL an issuer that can't show that a key it retired was destroyed.
- The superior SHALL then revoke the key in the key history with `reason` `compromised`. The superior MAY also do so on its own findings, for example after a security incident at the issuer.
- A key revoked as `compromised` invalidates every attestation signed with it, including those issued before the compromise and those without `status` ([section 5.3](#53-verifying-the-issuer), step 6). An attestation's `iat` is set by whoever holds the key, so a forger could otherwise backdate.
- The issuer SHOULD then issue the holders of those attestations new ones, signed with a new key. Because this type is usually issued without holder binding and without a refresh token, that normally means contacting the holders.

### 5.6 Accepted risk

An attacker who obtains a private signing key can sign attestations with an `iat` within that key's signing period, and a Relying Party will accept them until the key is revoked as compromised. Step 5 of [section 5.3](#53-verifying-the-issuer) can't prevent this, because the attacker chooses the `iat`.

The rules of this chapter limit the risk in three ways. Destroying a key at the end of its signing period means a retired key can't be stolen later. Revocation as `compromised` stops a known theft, for past and future attestations alike. Short signing periods limit how many genuine attestations a revocation invalidates. What remains is a theft that is never discovered: its forgeries stay acceptable for as long as the key history lists the key.

The alternatives were considered. Short-lived attestations that the wallet refreshes keep the risk to the lifetime of one attestation, but conflict with portability and presentation by a third party ([section 4.3](#43-holder-binding)) and end with the issuer. A trusted timestamp at issuance would prove *T*, but needs a timestamp authority for every issuance, and compact SD-JWT VC can't carry one. This Rulebook accepts the remaining risk in exchange for attestations that stay valid as long as the achievement does.

### 5.7 Issuers that leave the federation

- An issuer that leaves the federation in good standing SHALL destroy its private signing keys. Its superior SHALL end the signing periods of its keys that are still in their signing period, by revoking them with `reason` `superseded` and a `revoked_at` at the time of leaving, and SHALL keep serving the key history with `subordinate_status` `former` ([Subordinate Historical Keys]).
- If the superior removes the issuer from the federation, for example for issuing attestations it shouldn't have, the superior decides whether the attestations it already issued remain trustworthy. If not, it SHALL revoke the issuer's keys as `compromised`.
- An Intermediate that leaves the federation, or stops serving the key history of a former subordinate, SHALL hand the key history over to its own superior, which then serves it. The trust anchor serves the key histories that reach it.
- For an issuer that has no valid trust chain, a Relying Party SHALL query the key history at its last known superior if that has a valid trust chain, and otherwise at the trust anchor. It SHALL then apply steps 1 and 3 to 7 of [section 5.3](#53-verifying-the-issuer) and require `subordinate_status` `former` in the key history.

## 6 Validity and revocation

### 6.1 Validity period

The validity of an attestation of this type is the validity of the achievement: `nbf` and `exp` are the Open Badges `validFrom` and `validUntil` ([section 2.7](#27-conditional-metadata)). An attestation is valid from `iat`, or from `nbf` if present. Many achievements, such as degrees, don't expire, and an attestation of them is issued without `exp`.

- An issuer SHALL NOT give an attestation an `exp` later than the end of the achievement's validity.
- An issuer SHOULD give the attestation an `exp` equal to the end of the achievement's validity, and no `exp` if the achievement doesn't expire. An issuer MAY give an earlier `exp`, for example because it refreshes its attestations regularly, but that is the exception: the attestation then doesn't show how long the achievement is valid ([Annex A](#annex-a-open-issues)).

Key rotation doesn't shorten the validity of an attestation ([section 5.4](#54-signing-keys-and-their-history)).

A Relying Party that needs a recent proof, for example because achievements of the kind it accepts are often withdrawn, MAY refuse an attestation whose `iat` is older than a limit it sets. It SHOULD then tell the holder the limit and why it needs a recent proof, for example in its terms and in the message it shows when it refuses an attestation. The holder can then obtain a new attestation from the issuer.

### 6.2 Revocation model

An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. Suspension is not used.

An attestation without `status` can't be revoked on its own. Its `exp`, if any, and the age limits Relying Parties may set ([section 6.1](#61-validity-period)) are then the only limits on its use, apart from a compromise of the key that signed it, which invalidates every attestation signed with that key ([section 5.5](#55-key-compromise)).

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

### 6.3 When an attestation is revoked

Revocation through `status` applies only to attestations that carry it; a key compromise applies to every attestation signed with the key. Each deadline counts from the moment the issuer records or learns of the event.

| Event | Action | Decided by | Takes effect within |
| --- | --- | --- | --- |
| The fact the attestation proves ends or changes | Revoke, if the achievement is withdrawn, or its recorded data changes, before the attestation's `exp`. The issuer MAY issue a new attestation with the changed data. The end of an achievement's validity needs no revocation: `exp` covers it. | The issuer, or the `source` that assessed the achievement | 7 days |
| The attestation was issued with wrong data or to the wrong person | Revoke | The issuer | 3 business days |
| The issuer's signing key is compromised | The issuer tells its superior, which revokes the key as `compromised` in the key history ([section 5.5](#55-key-compromise)). That invalidates every attestation signed with the key, with or without `status`. The issuer SHOULD re-issue them with a new key. | The issuer, or the superior on its own findings | 24 hours |
| The holder asks for revocation | Revoke the attestations the holder names | The issuer, on the holder's request | 3 business days |
| The holder's key or device is lost or compromised | Revoke, on the holder's request ([section 6.4](#64-revocation-at-the-holders-request)) | The issuer, on the holder's request | 3 business days |
| The issuer loses the right to issue this type | No revocation if it leaves the federation in good standing: its attestations stay valid ([section 5.7](#57-issuers-that-leave-the-federation)). If it is removed for issuing attestations it shouldn't have, the superior MAY revoke its keys as `compromised`. | The issuer's superior | When the superior publishes the key history |

### 6.4 Revocation at the holder's request

The holder MAY ask the issuer to revoke attestations issued to them. An issuer that issues attestations with `status` SHALL provide a channel for that. The holder authenticates in the way the issuer accepted at issuance ([section 4.2](#42-identification-of-the-subject)), or in another way the issuer offers, so that a lost device doesn't prevent the request. This version doesn't define requests made on the holder's behalf.

Deleting an attestation from a wallet doesn't revoke it.

### 6.5 Status publication

These values apply to attestations that carry `status`.

| Measure | Value |
| --- | --- |
| From a revocation decision to the published status | 24 hours |
| Maximum age of a status list an issuer publishes | 24 hours |
| Maximum age of a status list a Relying Party may rely on | The Relying Party's decision |

A Relying Party decides from its own risk assessment how old a status list it relies on, and what it does when it can't fetch the status. An attestation of this type proves an achievement, not an identity; a Relying Party that grants something of value on it, such as a job or admission to studies, may want a status list no older than the issuer's 24 hours.

## 7 Compliance and change

### 7.1 Legal category and applicable law

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Applicable law:** no sector-specific law. National law may restrict processing a national identity number carried in `identifier`, and so who may request it ([section 4.6](#46-data-minimisation)).

### 7.2 Catalogue record

The `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

| `SchemaMeta` field | Value | Defined in |
| --- | --- | --- |
| `version` | `0.3.0` | The table of versions |
| `attestationLoS` | `iso_18045_basic` | [Sections 4.2](#42-identification-of-the-subject) and [4.3](#43-holder-binding): identification isn't fixed, and the attestation isn't necessarily bound to a secure device |
| `bindingType` | `none` | [Section 4.3](#43-holder-binding) |
| `supportedFormats` | `dc+sd-jwt` | [Chapter 3](#3-attestation-encoding) |
| `schemaURIs` | `https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json` | [Section 3.2](#32-sd-jwt-vc-based-encoding) |
| `trustedAuthorities` | `openid_federation`, `https://findy.trustregistry.eu` | [Section 5.1](#51-trust-model) |

### 7.3 Versions and changes

- This Rulebook is versioned *major.minor*. Versions before 1.0 are drafts; 1.0 is the first accepted version. The `version` of the catalogue record is the Rulebook version with a patch number.
- The type metadata is versioned with [Semantic Versioning](https://semver.org/), and each version has its own `vct` URL. A change that existing Relying Parties or wallets would misread needs a new major version: removing or renaming a claim, changing its meaning or encoding, or making an optional claim mandatory. A new optional claim or label needs a new minor version, and a fix to a text a new patch version. Changes to the rules alone, such as a deadline, need only a new Rulebook version.
- Changes are proposed through the contact address above and decided by the Schema Provider. This draft sets no notice period for changes ([Annex A](#annex-a-open-issues)).
- Attestations of a superseded type version stay valid and verifiable until they expire or are revoked. Earlier Rulebook versions stay published at their URLs.

### 7.4 Deviations

- **Holder binding.** TS11's `bindingType` can't express the attribute-based binding of [section 4.3](#43-holder-binding); the catalogue record says `none`.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | [ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf) |
| [Open Badges 3.0] | [1EdTech Open Badges Specification 3.0](https://www.imsglobal.org/spec/ob/v3p0) |
| [PID Rulebook] | [EUDI Wallet, PID Rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md) |
| [VCT] | [Open Badge SD-JWT VC Type Metadata, 4.0.0](https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json) |
| [SD-JWT VC] | [IETF, SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) |
| [HAIP] | [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html) |
| [OpenID4VCI] | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [OpenID4VP] | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) |
| [OpenID Federation] | [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) |
| [Subordinate Historical Keys] | [OpenID Federation Subordinate Historical Keys 1.0, draft 00](../../../specs/openid-federation-subordinate-historical-keys-1_0.md), proposed with this Rulebook |
| [DIIP] | [Decentralized Identity Interop Profile (DIIP)](https://fidescommunity.github.io/DIIP/) |
| [Token Status List] | [IETF, Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) |
| [OIDC] | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) |
| [RFC 7519] | [JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) |
| [RFC 7638] | [JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638) |
| [RFC 7800] | [Proof-of-Possession Key Semantics for JWTs](https://www.rfc-editor.org/rfc/rfc7800) |
| [W3C SRI] | [Subresource Integrity](https://www.w3.org/TR/sri/) |

## Annex A: Open issues

Questions to resolve before version 1.0:

1. **Key history extension.** [Section 5.4](#54-signing-keys-and-their-history) relies on [Subordinate Historical Keys], drafted with this Rulebook and not yet an OpenID Foundation specification. The plan is to propose it to the OpenID Connect Working Group, next to the Subordinate Events and Extended Subordinate Listing drafts. Until then, every superior of an issuer in this federation has to implement it.
2. **Validity of the achievement in the attestation.** An issuer that gives an attestation an earlier `exp` than the achievement's `validUntil` ([section 6.1](#61-validity-period)) has no claim to carry `validUntil` itself. A minor version of the type metadata could add optional `validFrom` and `validUntil` claims.
3. **Recognising issuers of an achievement.** A Relying Party can't tell from the trust chain that an issuer may award a particular achievement, such as a degree of a particular university ([section 4.5](#45-verification-by-a-relying-party)). A trust mark, or a link between `iss` and the `source` it names, would let it.
4. **Notice of changes.** [Section 7.3](#73-versions-and-changes) sets no notice period before a new Rulebook version takes effect. Version 1.0 should.

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[ETSI TS 119 472-1]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[Open Badges 3.0]: https://www.imsglobal.org/spec/ob/v3p0
[PID Rulebook]: https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md
[VCT]: https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json
[SD-JWT VC]: https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/
[HAIP]: https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html
[OpenID4VCI]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html
[OpenID4VP]: https://openid.net/specs/openid-4-verifiable-presentations-1_0.html
[OpenID Federation]: https://openid.net/specs/openid-federation-1_0.html
[Subordinate Historical Keys]: ../../../specs/openid-federation-subordinate-historical-keys-1_0.md
[DIIP]: https://fidescommunity.github.io/DIIP/
[Token Status List]: https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
[OIDC]: https://openid.net/specs/openid-connect-core-1_0.html
[RFC 7519]: https://www.rfc-editor.org/rfc/rfc7519
[RFC 7638]: https://www.rfc-editor.org/rfc/rfc7638
[RFC 7800]: https://www.rfc-editor.org/rfc/rfc7800
[W3C SRI]: https://www.w3.org/TR/sri/
