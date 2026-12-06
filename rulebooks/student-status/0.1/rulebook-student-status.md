# Attestation Rulebook for attestations of type Student status

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-06 | Draft, not accepted | First draft. |

**Schema Provider:** Findynet Cooperative

**Contact and feedback:** [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues)

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Student status*, issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the holder is enrolled as a student at an educational institution until a given date, according to the issuer's study records. A typical use is a discount for students, where the Relying Party needs to know only that the holder is enrolled, at what level, and until when.

A Student status is a non-qualified electronic attestation of attributes (EAA). Any issuer in the federation of [chapter 5](#5-trust-anchors) can issue it: the educational institution itself, or a service that reads a study register or the institution's records. The type doesn't depend on a particular national register or kind of educational institution.

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in seven languages and a card template). This Rulebook adds the rules the type metadata can't express: the meaning and format of each claim, which claims are mandatory, which may or must be selectively disclosable, holder binding, trust and revocation.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of an encoding. Chapter 3 specifies the SD-JWT VC encoding, the only one this version defines. Chapters 4 to 6 cover usage, trust anchors and revocation, and chapter 7 compliance. Annex A lists the open issues of this draft.

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF]. In addition:

- **Educational institution:** a school, college, university or other organisation that admits students to education and keeps records of their enrolment.
- **Enrolled:** registered as a student who is attending or entitled to attend education at the institution, as opposed to, for example, a student whose studies are suspended or who has graduated.
- **Study records:** the records of the holder's enrolment kept by the educational institution, or a register that holds those records on behalf of institutions.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are flat, in the style of the EU PID ([PID Rulebook]): each is a single value that a Relying Party can request on its own. The holder's name and date of birth use the names the PID uses, so a Relying Party can compare them with a PID.

An attestation of this type states one fact: the holder is a student at the institution named in it until `expiry_date`. An issuer SHALL NOT issue it to a holder whom its study records don't show as enrolled on the day of issuance.

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA (requirement EAA-5.2.2.1-01).

Data types: *string* is a JSON string. *full-date* is a date in the format `YYYY-MM-DD` of [RFC 3339], section 5.6, without a time zone. *number* is a JSON number.

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `enrolment_status` | The holder's enrolment status. Its only value in this version is `enrolled`. | string | `enrolled` |
| `institution_name` | The name of the educational institution, in the language the institution uses for its official name. | string | `Example University` |
| `expiry_date` | The last day on which the attestation shows the holder as a student. It SHALL NOT be later than one month after the end of the registration period for which the study records show the holder as enrolled: a semester or an academic year, as the institution registers its students. The month lets the holder keep the status while registering for the next period. | full-date | `2027-08-31` |
| `issuance_date` | The date on which the issuer checked the enrolment from the study records, normally the date of `iat`. | full-date | `2026-10-20` |

### 2.3 Optional attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `sub` | Identifier of the holder as a student, such as a learner number in a national register or the institution's student number. It SHOULD be a URI. | string | `urn:uuid:5b8e2f14-7c3a-4d9e-b1f6-0a2c4e6d8f13` |
| `given_name` | All of the holder's first names, as in the PID. | string | `Alexandra Maria` |
| `family_name` | The holder's surname(s), as in the PID. | string | `Example` |
| `birthdate` | The holder's date of birth, as in the PID. | full-date | `2004-03-14` |
| `institution_id` | A globally unique identifier of the educational institution, such as a URL, a URN or an OID. | string | `https://university.example.com` |
| `institution_code` | The institution's number or code in a national register of educational institutions of `issuing_country`. | string | `00042` |
| `education_level` | The level of the education the holder is enrolled in, as a code. It SHOULD be an [ISCED 2011] level, from `0` to `8`, so that Relying Parties in other countries can interpret it. | string | `6` |
| `education_level_name` | The name of the level in `education_level`, for display. | string | `Bachelor's or equivalent level` |
| `education_type` | The type or sector of the education the holder is enrolled in, as a code of the issuer's or a national classification. | string | `higher_education` |
| `education_type_name` | The name of the type in `education_type`, for display. | string | `Higher education` |
| `programme` | The name of the degree programme or course of study the holder is enrolled in. | string | `Bachelor of Science in Computer Science` |
| `start_date` | The date on which the holder's current studies at the institution started. It reveals how long the holder has studied. | full-date | `2024-09-01` |
| `issuing_country` | The country of the educational institution, as an [ISO 3166-1] alpha-2 code. National codes in `institution_code`, `education_level` and `education_type` follow the registers and classifications of this country. | string | `FI` |

An issuer SHALL leave out an attribute its study records don't hold. It SHALL NOT fill one with a placeholder value.

### 2.4 Conditional attributes

- If `education_level` is present, `education_level_name` SHOULD be present, and the other way round. The same applies to `education_type` and `education_type_name`. Wallets show the name; Relying Parties compare the code.
- If `institution_code` is present, `issuing_country` SHALL be present, because the code means nothing without its register.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json` |
| `iss` | The issuer. It SHALL be the issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://badges.example.com` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1792476000` |
| `exp` | End of validity. It SHALL NOT be later than the end of the day of `expiry_date`, and Relying Parties SHALL use `exp`, not `expiry_date`, to decide whether the attestation is valid. | number (seconds since the epoch) | `1819756799` |

`expiry_date` and `issuance_date` repeat `exp` and `iat` as dates because wallets show JWT times poorly and a card template can only show claims.

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-4bSFE0xuUgu9VUmGhtWvMA7U6anY/hjRuD3XYDF6Kns=` |
| `cnf` | The public key the attestation is bound to ([chapter 4](#4-attestation-usage)). It SHOULD be present. | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://badges.example.com` |
| `nbf` | Start of validity. | number | `1792476000` |
| `jti` | Identifier of the attestation. | string | `urn:uuid:2e6f9b3c-1a7d-4c58-9e02-7b4d3f8a6c91` |
| `status` | Status information for revocation ([chapter 6](#6-revocation)). | object | `{"status_list": {"idx": 731, "uri": "https://badges.example.com/status/1"}}` |

### 2.7 Conditional metadata

None.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT header `typ` `dc+sd-jwt`.

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a profile for high-assurance credentials. An attestation of this type is a non-qualified EAA, issued at the level of security of the catalogue record.

The Verifiable Credential Type is:

```text
https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL. The type metadata's SHA-256 integrity value is `sha256-4bSFE0xuUgu9VUmGhtWvMA7U6anY/hjRuD3XYDF6Kns=`.

Each attribute of chapter 2 is encoded as a top-level claim of the same name, with a JSON string value.

#### Selective disclosure

Following ARB_30, and in line with the `sd` values of the type metadata:

- The claims that identify the holder (`sub`, `given_name`, `family_name` and `birthdate`) SHALL be selectively disclosable. The holder can then prove enrolment without revealing who they are.
- `start_date` SHALL be selectively disclosable. The holder can then prove enrolment without revealing how long they have studied.
- `institution_name`, `institution_id`, `institution_code` and `programme` MAY be selectively disclosable, at the issuer's choice. They reveal where the holder studies, which a Relying Party giving a general student discount doesn't need. Issuers SHOULD make them selectively disclosable.
- `enrolment_status`, `expiry_date`, `issuance_date`, `education_level`, `education_level_name`, `education_type`, `education_type_name` and `issuing_country` SHALL NOT be selectively disclosable (type metadata `sd` `never`). They describe the status rather than the person and are always shown.
- The metadata of sections 2.5 and 2.6 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable, because an attestation identifier lets Relying Parties link presentations.

#### Claims registered with IANA

| Data Identifier | Attribute identifier | Encoding format | Reference/Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `sub` | `sub` | string | [RFC 7519], section 4.1.2 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `birthdate` | `birthdate` | string | [OIDC], section 5.1, as `YYYY-MM-DD` | MUST |
| `iss` | `iss` | string | [RFC 7519], section 4.1.1 | MUST NOT |
| `iat` | `iat` | number | [RFC 7519], section 4.1.6 | MUST NOT |
| `nbf` | `nbf` | number | [RFC 7519], section 4.1.5 | MUST NOT |
| `exp` | `exp` | number | [RFC 7519], section 4.1.4 | MUST NOT |
| `jti` | `jti` | string | [RFC 7519], section 4.1.7 | MAY |
| `cnf` | `cnf` | object | [RFC 7800] | MUST NOT |
| `vct` | `vct` | string | [SD-JWT VC] | MUST NOT |
| `vct#integrity` | `vct#integrity` | string | [SD-JWT VC] | MUST NOT |
| `status` | `status` | object | [Token Status List] | MUST NOT |

`status` is the claim for a status list, so the enrolment is carried as `enrolment_status`.

#### Private names specific to this attestation type

Following ARB_06b, the following claim names are Private Names specific to this attestation type, with the semantics of chapter 2. `expiry_date`, `issuance_date` and `issuing_country` have the names the PID uses for its own administrative attributes, with the corresponding meaning for this attestation.

| Data Identifier | Attribute identifier | Encoding format | Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `enrolment_status` | `enrolment_status` | string | Only value `enrolled` | MUST NOT |
| `institution_name` | `institution_name` | string | | MAY |
| `institution_id` | `institution_id` | string | | MAY |
| `institution_code` | `institution_code` | string | | MAY |
| `education_level` | `education_level` | string | ISCED 2011 level recommended | MUST NOT |
| `education_level_name` | `education_level_name` | string | | MUST NOT |
| `education_type` | `education_type` | string | | MUST NOT |
| `education_type_name` | `education_type_name` | string | | MUST NOT |
| `programme` | `programme` | string | | MAY |
| `start_date` | `start_date` | string | `YYYY-MM-DD` | MUST |
| `expiry_date` | `expiry_date` | string | `YYYY-MM-DD` | MUST NOT |
| `issuance_date` | `issuance_date` | string | `YYYY-MM-DD` | MUST NOT |
| `issuing_country` | `issuing_country` | string | ISO 3166-1 alpha-2 | MUST NOT |
| `fed` | `fed` | string | The issuer's OpenID Federation Entity Identifier, as [DIIP] uses it | MUST NOT |

Issuers MAY add further claims for their own purposes. Such claims SHOULD use collision-resistant names (Public Names as defined in [RFC 7519]) and SHOULD be selectively disclosable. Relying Parties SHALL ignore claims they don't understand.

#### Example

The repository's [example credential](../../../examples/sd-jwt-vc/student-status-claims.json) shows the claims before signing, and [`student-status.sd-jwt`](../../../examples/sd-jwt-vc/student-status.sd-jwt) the issued SD-JWT VC. The claims before signing, with the claims the issuer adds when signing:

```json
{
  "vct": "https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json",
  "vct#integrity": "sha256-4bSFE0xuUgu9VUmGhtWvMA7U6anY/hjRuD3XYDF6Kns=",
  "iss": "https://badges.example.com",
  "iat": 1792476000,
  "exp": 1819756799,
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } },
  "sub": "urn:uuid:5b8e2f14-7c3a-4d9e-b1f6-0a2c4e6d8f13",
  "given_name": "Alexandra Maria",
  "family_name": "Example",
  "birthdate": "2004-03-14",
  "enrolment_status": "enrolled",
  "institution_name": "Example University",
  "institution_id": "https://university.example.com",
  "institution_code": "00042",
  "education_level": "6",
  "education_level_name": "Bachelor's or equivalent level",
  "education_type": "higher_education",
  "education_type_name": "Higher education",
  "programme": "Bachelor of Science in Computer Science",
  "start_date": "2024-09-01",
  "expiry_date": "2027-08-31",
  "issuance_date": "2026-10-20",
  "issuing_country": "FI"
}
```

A Relying Party that gives a discount to students in higher education can ask for no more than this ([DCQL query](../../../examples/dcql-query-student-status.json)):

```json
{
  "credentials": [
    {
      "id": "student_status",
      "format": "dc+sd-jwt",
      "meta": {
        "vct_values": ["https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json"]
      },
      "claims": [
        { "path": ["enrolment_status"], "values": ["enrolled"] },
        { "path": ["education_level"], "values": ["6"] },
        { "path": ["expiry_date"] }
      ]
    }
  ]
}
```

### 3.3 W3C Verifiable Credentials Data Model-based encoding

This version of the Rulebook doesn't define a W3C VCDM encoding.

## 4 Attestation usage

An attestation of this type is meant to be presented by the student themself, for example to get a student discount in a shop, on public transport or at a museum. The main risk is that a holder lets someone else use it. Holder binding with a key is therefore recommended, and the catalogue record says `bindingType` `key`:

- An issuer SHOULD bind the attestation to a key of the Wallet Unit with a `cnf` claim. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession).
- A holder presenting a key-bound attestation SHALL present it with a Key Binding JWT, as [SD-JWT VC] specifies.
- A Relying Party SHOULD prefer key-bound attestations. It MAY accept an attestation without `cnf`. It SHALL NOT accept a key-bound attestation that is presented without a valid Key Binding JWT.

Key binding shows that the attestation is presented from the Wallet Unit it was issued to. It doesn't show that the person presenting it is the student, because issuers aren't required to authenticate the holder at a particular level before issuance (see below). A Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request `given_name` and `family_name`, MAY also request `birthdate`, and SHALL check them against the person's identity in some other way, for example against a PID presented in the same transaction or an identity document the person shows. An attestation without these claims can't be linked to a person in this way. The same check applies to attestations without `cnf`, which are bearer credentials.

Issuance without key binding is allowed for wallets that can't hold device-bound credentials, and so that an issuer can issue to a holder who wants to move between wallets.

An attestation of this type is not cryptographically bound to another attestation, such as a PID: there is no approved method for that yet.

A Relying Party SHOULD request only the claims it needs. A discount usually needs only `enrolment_status`, `expiry_date` and perhaps `education_level` or `education_type`. This Rulebook places no restriction on which Relying Parties may request the attestation.

Prior authentication of the user with a particular eID means isn't required by this Rulebook; it depends on how the issuer links the holder to the study records. Accordingly, the catalogue record gives the level of security `iso_18045_basic`. An issuer SHOULD nevertheless authenticate the holder in a way that matches its study records, for example with the institution's own login or a national eID, before issuing.

## 5 Trust anchors

Trust in issuers of this attestation type is established with [OpenID Federation].

- The trust anchor's Entity Identifier is `https://findy.trustregistry.eu`.
- Any entity in that federation MAY issue attestations of this type. An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains the key that signs the attestation, identified by the `kid` of the attestation's JWT header. It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.
- A Relying Party SHALL verify the attestation's signature with a key it has obtained through a valid trust chain to the trust anchor, and SHALL reject an attestation whose issuer has no valid trust chain.

Membership of the federation is what makes an issuer trusted. This Rulebook doesn't require the issuer to be the educational institution named in the attestation; `iss` and `institution_name` can name different organisations.

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

## 6 Revocation

A student status ends when the enrolment ends, which can be before `expiry_date`, for example when the student graduates, suspends their studies or leaves the institution.

- An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. If it does, it SHOULD revoke an attestation when its study records no longer show the holder as enrolled, and a Relying Party SHOULD check the status before accepting the attestation.
- An issuer that doesn't use a status list can't withdraw an attestation when the enrolment ends early. The limit on `expiry_date` in [section 2.2](#22-mandatory-attributes), the end of the registration period plus one month, bounds how long such an attestation stays valid.

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

## 7 Compliance

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Format:** SD-JWT VC ([SD-JWT VC]), issued over [OpenID4VCI] and presented over [OpenID4VP].
- **Data model:** this Rulebook, with attribute names from the EU PID ([PID Rulebook]) and OpenID Connect ([OIDC]) where they exist.
- **Trust model:** [OpenID Federation].
- **Catalogue record:** the `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [PID Rulebook] | [EUDI Wallet Attestation Rulebooks Catalog: PID Rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | [ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf) |
| [ISCED 2011] | [UNESCO, International Standard Classification of Education (ISCED) 2011](https://uis.unesco.org/en/topic/international-standard-classification-education-isced) |
| [ISO 3166-1] | [ISO 3166-1, Codes for the representation of names of countries and their subdivisions, Part 1: Country code](https://www.iso.org/iso-3166-country-codes.html) |
| [VCT] | [Student status SD-JWT VC Type Metadata, 3.1.0](https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json) |
| [SD-JWT VC] | [IETF, SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) |
| [HAIP] | [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html) |
| [OpenID4VCI] | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [OpenID4VP] | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) |
| [OpenID Federation] | [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) |
| [DIIP] | [Decentralized Identity Interop Profile (DIIP)](https://fidescommunity.github.io/DIIP/) |
| [Token Status List] | [IETF, Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) |
| [OIDC] | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) |
| [RFC 3339] | [Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) |
| [RFC 7519] | [JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) |
| [RFC 7800] | [Proof-of-Possession Key Semantics for JWTs](https://www.rfc-editor.org/rfc/rfc7800) |
| [W3C SRI] | [Subresource Integrity](https://www.w3.org/TR/sri/) |

## Annex A: Open issues

Questions to resolve before version 1.0:

1. **Classifications.** No claim says which classification `education_level` and `education_type` follow. This version recommends ISCED 2011 for the level and leaves the type to the issuer. A later version may fix the classifications or add claims that name them.
2. **Who may issue.** Any member of the federation may issue, whatever its relation to the institution. A later version may require the issuer to be the institution or a register that holds its records, if the federation doesn't vet issuers of this type.

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[PID Rulebook]: https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[ETSI TS 119 472-1]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
[ISCED 2011]: https://uis.unesco.org/en/topic/international-standard-classification-education-isced
[ISO 3166-1]: https://www.iso.org/iso-3166-country-codes.html
[VCT]: https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json
[SD-JWT VC]: https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/
[HAIP]: https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html
[OpenID4VCI]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html
[OpenID4VP]: https://openid.net/specs/openid-4-verifiable-presentations-1_0.html
[OpenID Federation]: https://openid.net/specs/openid-federation-1_0.html
[DIIP]: https://fidescommunity.github.io/DIIP/
[Token Status List]: https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
[OIDC]: https://openid.net/specs/openid-connect-core-1_0.html
[RFC 3339]: https://www.rfc-editor.org/rfc/rfc3339
[RFC 7519]: https://www.rfc-editor.org/rfc/rfc7519
[RFC 7800]: https://www.rfc-editor.org/rfc/rfc7800
[W3C SRI]: https://www.w3.org/TR/sri/
