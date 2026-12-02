# Attestation Rulebook for attestations of type Open Badge

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | Draft, not accepted | First draft. |

**Schema Provider:** Findynet Osuuskunta

**Contact and feedback:** [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues)

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

> This is a draft for discussion. It hasn't been accepted, and it isn't registered in the European Commission's catalogue of attestations. The trust anchor in [chapter 5](#5-trust-anchors) is a placeholder that changes in version 1.0. [Annex A](#annex-a-open-issues) lists the questions still open.

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Open Badge*: an [Open Badges 3.0] credential (`OpenBadgeCredential`) issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the holder has an achievement, such as a degree, a course, a skill or a certification, as recorded by the issuer.

An Open Badge is a non-qualified electronic attestation of attributes (EAA). Any issuer can issue it. The type doesn't depend on a national register or on a particular kind of educational institution.

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in seven languages and a card template). This Rulebook adds the rules the type metadata can't express: which claims are mandatory, which may or must be selectively disclosable, holder binding, trust and revocation.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of an encoding. Chapter 3 specifies the SD-JWT VC encoding, the only one this version defines. Chapters 4 to 6 cover usage, trust anchors and revocation, and chapter 7 compliance. Annex A lists the open issues of this draft.

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF] and of [Open Badges 3.0]. In addition:

- **Open Badges credential:** an `OpenBadgeCredential` as defined in [Open Badges 3.0], signed or unsigned, from which an attestation of this type is converted.
- **Open Badges term:** a property name defined in [Open Badges 3.0], with the semantics and data type that specification gives it.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are those of an Open Badges credential, under the same names and with the same semantics and data types. An issuer can therefore convert an Open Badges credential mechanically into an attestation of this type, and back. Three Open Badges properties are renamed, because the top level of the attestation describes the holder, as in OpenID Connect:

| Open Badges property | Attribute in this type |
| --- | --- |
| `name` (of the credential) | `credentialName` |
| `description` (of the credential) | `credentialDescription` |
| `image` (of the credential) | `credentialImage` |

The properties of `credentialSubject` become attributes at the top level. `credentialSubject.id` becomes `sub`. The holder's name is carried both as an Open Badges `identifier` and as the OpenID Connect attributes `name`, `given_name` and `family_name`, which the EU PID also uses. A Relying Party can then compare the name with a PID.

JSON-LD properties (`@context`, `type`, in nested objects too) and the Open Badges `proof` are left out. The attestation's own signature replaces the proof.

Following ARB_12 of [Topic 12], an attestation of this type MAY carry the `category` metadata of [ETSI TS 119 472-1] with the value `eaa:eu:non-qualified` ([section 2.6](#26-optional-metadata)).

The data types are those of [Open Badges 3.0]. *DateTime* is an ISO 8601 date and time in UTC, such as `2026-06-12T00:00:00Z`. Object types (*Achievement*, *Profile*, *Result*, …) are the Open Badges classes of the same name, without `type`.

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `achievement` | The achievement the holder has: its name, type, description, criteria and creator. `achievement.name` SHALL be present. | Achievement | `{"achievementType": "BachelorDegree", "name": "Bachelor of Science", …}` |

### 2.3 Optional attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `sub` | Identifier of the holder (`credentialSubject.id`). | URI | `urn:uuid:3f9a2c7e-5b1d-4e8f-a6c4-0d2e7b9f1a35` |
| `name` | The holder's full name. | string | `Alexandra Maria Example` |
| `given_name` | All of the holder's first names. | string | `Alexandra Maria` |
| `family_name` | The holder's surname(s). | string | `Example` |
| `identifier` | Identifiers of the holder, such as their name (`identityType: name`) or a national identifier. | array of IdentityObject | `[{"hashed": false, "identityType": "name", "identityHash": "Alexandra Maria Example"}]` |
| `credentialName` | Name of the credential. | string | `Bachelor of Science, Example University` |
| `credentialDescription` | Description of the credential. | string | `Bachelor's degree in computer science from Example University.` |
| `credentialImage` | Image representing the credential. | Image | `{"id": "https://badges.example.com/images/bachelor-degree.png"}` |
| `image` | Image representing the holder's achievement (`credentialSubject.image`). | Image | `{"id": "https://badges.example.com/images/holder-badge.png"}` |
| `awardedDate` | When the achievement was awarded. | DateTime | `2026-06-12T00:00:00Z` |
| `issuer` | The issuer as an Open Badges Profile. Its `id` SHALL equal `iss` ([section 2.5](#25-mandatory-metadata)). | Profile | `{"id": "https://badges.example.com", "name": "Example Badges"}` |
| `source` | The organisation that assessed the achievement on behalf of the issuer, such as the university that recorded a degree. | Profile | `{"id": "https://university.example.com", "name": "Example University"}` |
| `result` | Results of the achievement, such as grades. | array of Result | `[{"value": "5", "resultDescription": "urn:uuid:…"}]` |
| `creditsEarned` | Credits the holder earned. | number | `180` |
| `activityStartDate` | When the holder started the activity. | DateTime | `2023-09-01T00:00:00Z` |
| `activityEndDate` | When the holder completed the activity. | DateTime | `2026-05-31T00:00:00Z` |
| `term` | The academic term of the achievement. | string | `Spring 2026` |
| `role` | The holder's role in the activity. | string | `Team lead` |
| `evidence` | Evidence of the achievement. | array of Evidence | `[{"id": "https://badges.example.com/evidence/1", "name": "Thesis"}]` |
| `endorsement` | Endorsements of the credential, copied unchanged from the Open Badges credential, including their `@context`, `type` and `proof`. | array of EndorsementCredential | |
| `endorsementJwt` | Endorsements of the credential as compact JWS, copied unchanged. | array of string | |
| Other Open Badges terms | Any other property of the Open Badges credential or its `credentialSubject`, under its Open Badges name. | as in [Open Badges 3.0] | |

`endorsement` and `endorsementJwt` keep the endorser's signature, which breaks if they are changed. The same applies to endorsements nested in `issuer`, `source` or `achievement`.

### 2.4 Conditional attributes

None.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json` |
| `iss` | The issuer. It SHALL be the issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://badges.example.com` |

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-T1j+SLe0gmZD9ExNTRDzOFPg/QcaOJf5XXeewwsbmZA=` |
| `cnf` | The public key the attestation is bound to, if the issuer binds it ([chapter 4](#4-attestation-usage)). | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://badges.example.com` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1792108800` |
| `nbf` | Start of validity (Open Badges `validFrom`). | number | `1792108800` |
| `exp` | End of validity (Open Badges `validUntil`). | number | `1918339200` |
| `jti` | Identifier of the credential (Open Badges `id`). | string | `urn:uuid:7c1d4e2a-9f3b-4a6c-8e5d-2b7f0a913c48` |
| `status` | Status information for revocation ([chapter 6](#6-revocation)). | object | `{"status_list": {"idx": 4182, "uri": "https://badges.example.com/status/1"}}` |
| `category` | Legal category of the attestation (ARB_12). If present, its value SHALL be `eaa:eu:non-qualified`. | string | `eaa:eu:non-qualified` |

### 2.7 Conditional metadata

None.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT header `typ` `dc+sd-jwt`.

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a profile for high-assurance credentials. An attestation of this type is a non-qualified EAA, issued at the level of security of the catalogue record, and it isn't necessarily device-bound ([chapter 4](#4-attestation-usage)).

The Verifiable Credential Type is:

```text
https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL. The type metadata's SHA-256 integrity value is `sha256-T1j+SLe0gmZD9ExNTRDzOFPg/QcaOJf5XXeewwsbmZA=`.

Each attribute of chapter 2 is encoded as a top-level claim of the same name. Object and array attributes keep the JSON structure Open Badges gives them, without `type`.

#### Selective disclosure

Following ARB_30:

- The claims that identify the holder (`sub`, `name`, `given_name`, `family_name` and `identifier`) SHALL be selectively disclosable. The holder can then present the achievement without revealing who they are.
- The metadata of sections 2.5 and 2.6 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat`, `fed` and `category`. `jti` is the exception: it MAY be selectively disclosable, because a credential identifier lets Relying Parties link presentations.
- All other claims MAY be selectively disclosable, at the issuer's choice. This applies to every top-level claim, to every nested property and to every array entry, unless this list says otherwise.

The type metadata of version 3 doesn't carry Claim Selective Disclosure Metadata (ARB_31). A later version of the type metadata SHOULD add `"sd": "always"` to the holder's identifying claims and `"sd": "allowed"` to the others.

#### Claims registered with IANA

| Data Identifier | Attribute identifier | Encoding format | Reference/Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `sub` | `sub` | string | [RFC 7519], section 4.1.2 | MUST |
| `name` | `name` | string | [OIDC], section 5.1 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `iss` | `iss` | string | [RFC 7519], section 4.1.1 | MUST NOT |
| `iat` | `iat` | number | [RFC 7519], section 4.1.6 | MUST NOT |
| `nbf` | `nbf` | number | [RFC 7519], section 4.1.5 | MUST NOT |
| `exp` | `exp` | number | [RFC 7519], section 4.1.4 | MUST NOT |
| `jti` | `jti` | string | [RFC 7519], section 4.1.7 | MAY |
| `cnf` | `cnf` | object | [RFC 7800] | MUST NOT |
| `vct` | `vct` | string | [SD-JWT VC] | MUST NOT |
| `vct#integrity` | `vct#integrity` | string | [SD-JWT VC] | MUST NOT |
| `status` | `status` | object | [Token Status List] | MUST NOT |

#### Private names specific to this attestation type

Following ARB_06b, the following claim names are Private Names specific to this attestation type. Their semantics are those of the Open Badges term of the same name, or of the term given in the notes.

| Data Identifier | Attribute identifier | Encoding format | Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `identifier` | `identifier` | array of objects | Open Badges `credentialSubject.identifier` | MUST |
| `achievement` | `achievement` | object | Open Badges `credentialSubject.achievement` | MAY |
| `credentialName` | `credentialName` | string | Open Badges `name` of the credential | MAY |
| `credentialDescription` | `credentialDescription` | string | Open Badges `description` of the credential | MAY |
| `credentialImage` | `credentialImage` | object | Open Badges `image` of the credential | MAY |
| `image` | `image` | object | Open Badges `credentialSubject.image` | MAY |
| `awardedDate` | `awardedDate` | string | Open Badges `awardedDate` | MAY |
| `issuer` | `issuer` | object | Open Badges `issuer` (Profile) | MAY |
| `source` | `source` | object | Open Badges `credentialSubject.source` (Profile) | MAY |
| `result` | `result` | array of objects | Open Badges `credentialSubject.result` | MAY |
| `creditsEarned` | `creditsEarned` | number | Open Badges `credentialSubject.creditsEarned` | MAY |
| `activityStartDate` | `activityStartDate` | string | Open Badges `credentialSubject.activityStartDate` | MAY |
| `activityEndDate` | `activityEndDate` | string | Open Badges `credentialSubject.activityEndDate` | MAY |
| `term` | `term` | string | Open Badges `credentialSubject.term` | MAY |
| `role` | `role` | string | Open Badges `credentialSubject.role` | MAY |
| `evidence` | `evidence` | array of objects | Open Badges `evidence` | MAY |
| `endorsement` | `endorsement` | array of objects | Open Badges `endorsement` | MAY |
| `endorsementJwt` | `endorsementJwt` | array of strings | Open Badges `endorsementJwt` | MAY |
| `fed` | `fed` | string | The issuer's OpenID Federation Entity Identifier, as [DIIP] uses it | MUST NOT |
| `category` | `category` | string | [ETSI TS 119 472-1]; value `eaa:eu:non-qualified` | MUST NOT |
| other Open Badges terms | the Open Badges name | as in [Open Badges 3.0] | | MAY |

Issuers MAY add further claims for their own purposes, such as flat text versions of a grade for wallets that show nested claims poorly. Such claims SHOULD use collision-resistant names (Public Names as defined in [RFC 7519]) unless they are Open Badges terms. Relying Parties SHALL ignore claims they don't understand.

#### Example

The repository's [example credential](../../../examples/sd-jwt-vc/openbadge-claims.json) shows the claims before signing, and [`openbadge.sd-jwt`](../../../examples/sd-jwt-vc/openbadge.sd-jwt) the issued SD-JWT VC. In the example, every claim except `iss`, `iat`, `vct`, `vct#integrity`, `status` and `cnf` is selectively disclosable. The claims before signing, abridged and with the claims the issuer adds when signing:

```json
{
  "vct": "https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json",
  "vct#integrity": "sha256-T1j+SLe0gmZD9ExNTRDzOFPg/QcaOJf5XXeewwsbmZA=",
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

## 4 Attestation usage

Holder binding is optional, and the catalogue record says `bindingType` `none`.

- An issuer MAY bind the attestation to a key of the Wallet Unit with a `cnf` claim, for example because a wallet refuses unbound credentials. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession).
- A Relying Party SHALL NOT reject an attestation of this type only because it has no `cnf`, or because it is presented without a Key Binding JWT.

The reasons are:

- **Portability.** The holder should be able to move the attestation from one wallet to another. A device-bound attestation can't be moved, only issued again.
- **Presentation by a third party.** The subject isn't always the one who presents the attestation. For example, an employer may present an employee's attestation to an authority as proof that the employee has a skill.
- **Weak grounds for a device key.** Issuers of this type don't necessarily authenticate the holder strongly. For example, an issuer may issue from a study record that the subject shared as a link, and anyone who has the link can obtain the attestation. A device key would then prove possession of a key, not that the holder is the subject.

The subject is identified by the attributes instead. An attestation of this type normally carries the subject's name (`name`, `given_name`, `family_name` and `identifier`), and a Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request those claims and compare them with a PID or another identity attestation presented in the same transaction. A holder who withholds the name presents a bearer credential, which proves only that some person has the achievement.

This attribute-based binding can't be expressed in the catalogue record: TS11's `bindingType` values `claim`, `key` and `biometric` are forms of cryptographic or biometric binding.

An attestation of this type is not cryptographically bound to another attestation, such as a PID. This Rulebook doesn't use the `cryptographically_bound_to` attribute (ARB_28).

The attestation is meant for presentation to any Relying Party that accepts proof of an achievement, such as an employer, an educational institution or a service giving a benefit to holders of a qualification. This Rulebook places no restriction on which Relying Parties may request it. Prior authentication of the user with a particular eID means isn't required by this Rulebook; it depends on how the issuer establishes the achievement.

## 5 Trust anchors

Trust in issuers of this attestation type is established with [OpenID Federation].

- The trust anchor's Entity Identifier is `https://findy.trustregistry.eu`. **This is a placeholder for version 0.1 and will change in version 1.0.**
- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains the key that signs the attestation, identified by the `kid` of the attestation's JWT header. It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.
- A Relying Party SHALL verify the attestation's signature with a key it has obtained through a valid trust chain to the trust anchor, and SHALL reject an attestation whose issuer has no valid trust chain.

The federation MAY use trust marks to show that an issuer is entitled to issue this type. Version 0.1 doesn't define one ([Annex A](#annex-a-open-issues), item 2).

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3). [EC TS11] allows OpenID Federation only for non-qualified EAAs, which this type is.

## 6 Revocation

An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. If it does, a Relying Party SHOULD check the status before accepting the attestation.

An issuer that doesn't use a status list SHOULD give the attestation an `exp` that is no later than the end of the achievement's validity, if the achievement expires. Many achievements, such as degrees, don't expire, and an attestation of them can be issued without `exp`.

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

## 7 Compliance

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Format:** SD-JWT VC ([SD-JWT VC]), issued over [OpenID4VCI] and presented over [OpenID4VP]. Not the [HAIP] profile, which is meant for high-assurance credentials ([section 3.2](#32-sd-jwt-vc-based-encoding)).
- **Data model:** [Open Badges 3.0] (1EdTech).
- **Trust model:** [OpenID Federation], which [EC TS11] allows for non-qualified EAAs.
- **Catalogue record:** the `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | ETSI TS 119 472-1, Profiles for Electronic Attestation of Attributes; Part 1: General requirements |
| [Open Badges 3.0] | [1EdTech Open Badges Specification 3.0](https://www.imsglobal.org/spec/ob/v3p0) |
| [VCT] | [Open Badge SD-JWT VC Type Metadata, v3](https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json) |
| [SD-JWT VC] | [IETF, SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) |
| [HAIP] | [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html) |
| [OpenID4VCI] | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [OpenID4VP] | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) |
| [OpenID Federation] | [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) |
| [DIIP] | [Decentralized Identity Interop Profile (DIIP)](https://fidescommunity.github.io/DIIP/) |
| [Token Status List] | [IETF, Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) |
| [OIDC] | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) |
| [RFC 7519] | [JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) |
| [RFC 7800] | [Proof-of-Possession Key Semantics for JWTs](https://www.rfc-editor.org/rfc/rfc7800) |
| [W3C SRI] | [Subresource Integrity](https://www.w3.org/TR/sri/) |

## Annex A: Open issues

Questions to resolve before version 1.0:

1. **Trust anchor.** `https://findy.trustregistry.eu` is a placeholder. Version 1.0 names the federation's real trust anchor, in this Rulebook and in `schema-meta.json`.
2. **Entitlement to issue.** Should the federation have a trust mark for issuers of this type, and who grants it? Today any entity in the federation could issue an Open Badge.
3. **Level of security.** `schema-meta.json` gives `attestationLoS` `iso_18045_basic`. Issuers establish achievements in very different ways, so the Rulebook may need to state minimum issuance requirements ([OpenID4VCI], Annex D.2) or allow issuers to state a higher level.
4. **Attribute-based binding.** [Chapter 4](#4-attestation-usage) binds the attestation to its subject through the name claims, which TS11's `bindingType` can't express. Propose a value for it (for example to ETSI EN 319 482-3, which is based on TS11), or record `none` with a reference to chapter 4.
5. **Schema URI.** [EC TS11] says the catalogue provider assigns the persistent schema URI on registration. Agree whether the existing `vct` URL can be the schema URI, since it is already in issued attestations. Also agree the syntax of the optional `#integrity` suffix for `rulebookURI` and `uri`; version 0.1 leaves it out.
6. **Selective disclosure metadata.** Publish a type metadata version with `sd` values that match [section 3.2](#32-sd-jwt-vc-based-encoding) (ARB_31).
7. **Versioning.** The type metadata is versioned v1, v2, v3; the Rulebook and `SchemaMeta` use SemVer. Decide how the two map from version 1.0 on.

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[Open Badges 3.0]: https://www.imsglobal.org/spec/ob/v3p0
[VCT]: https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json
[SD-JWT VC]: https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/
[HAIP]: https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html
[OpenID4VCI]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html
[OpenID4VP]: https://openid.net/specs/openid-4-verifiable-presentations-1_0.html
[OpenID Federation]: https://openid.net/specs/openid-federation-1_0.html
[DIIP]: https://fidescommunity.github.io/DIIP/
[Token Status List]: https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
[OIDC]: https://openid.net/specs/openid-connect-core-1_0.html
[RFC 7519]: https://www.rfc-editor.org/rfc/rfc7519
[RFC 7800]: https://www.rfc-editor.org/rfc/rfc7800
[W3C SRI]: https://www.w3.org/TR/sri/
