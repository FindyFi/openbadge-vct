# Attestation Rulebook for attestations of type Student status

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.2 | 2026-12-10 | Draft, not accepted | Rewritten on the Attestation Rulebook template of the catalogue of attestations: governing framework (section 1.2), the source of each attribute (chapter 2), eligibility and identification (4.1, 4.2), several attestations (4.4), checks by a Relying Party (4.5), data minimisation (4.6), revocation events with deadlines and status numbers (6.3 to 6.5), versions and changes (7.3), deviations (7.4). Further claims an issuer adds SHALL NOT carry other facts about the holder. The attestation type and its claims don't change. |
| 0.1 | 2026-12-06 | Superseded by version 0.2 | First draft. |

**Schema Provider:** Findynet Cooperative

**Governing framework:** the rules of the Findynet Network and of the Eligibility Verification Ecosystem ([section 1.2](#12-governing-framework))

**Contact and feedback:** [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues)

**Security contact:** members of the Findynet Network report through the Network's incident reporting. Anyone else reports to Findynet Cooperative at [support@findy.fi](mailto:support@findy.fi), not in a public issue.

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Student status*, issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the holder, a natural person, is enrolled as a student at an educational institution until a given date, according to the issuer's study records. Its main use is as grounds for a discount for students, for example in a shop, on public transport or at a museum, where the Relying Party needs to know only that the holder is enrolled, at what level, and until when.

The attestation says only that the holder is enrolled. It doesn't say how the holder is doing in their studies: no grades, credits or progress.

Whether a student status entitles the holder to a discount, and to which one, is the Relying Party's decision. The attestation proves the fact; it grants nothing by itself.

A Student status is a non-qualified electronic attestation of attributes (EAA). Any issuer in the federation of [chapter 5](#5-trust-anchors) can issue it ([section 5.2](#52-who-may-issue)): the educational institution itself, or a service that reads a study register or the institution's records. The type doesn't depend on a particular national register or kind of educational institution.

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in seven languages and a card template). This Rulebook adds the rules the type metadata can't express: the meaning and format of each claim, which claims are mandatory, which may or must be selectively disclosable, who may receive and issue the attestation, holder binding, trust, validity and revocation.

### 1.2 Governing framework

Issuers of this type are bound by the rules of the Findynet Network and of the Eligibility Verification Ecosystem: the Network's rules through admission to the trust anchor of [chapter 5](#5-trust-anchors), and the Ecosystem's rules as participants of the Ecosystem. The Ecosystem's rules build on the Network's.

Relying Parties that are participants of the Eligibility Verification Ecosystem are bound by the same rules. Other Relying Parties are not: for them, the Relying Party requirements of this Rulebook describe what a correct verification is, not a contractual obligation.

| Topic | Where the rule is |
| --- | --- |
| Who may become an issuer of this type, and how one is removed | [Section 5.2](#52-who-may-issue) (any entity in the federation). Admission to and removal from the federation follow the Findynet Network's rules. |
| Identification of the subject at issuance | [Section 4.2](#42-identification-of-the-subject). [Section 7.4](#74-deviations) explains why it doesn't require the level of assurance of the Findynet Network's rules. |
| Revocation after a mis-issuance or a compromise of a signing key | The Findynet Network's rules. [Section 6.3](#63-when-an-attestation-is-revoked) adds deadlines; [section 7.4](#74-deviations) explains why attestations without `status` can't be revoked. |
| Reporting security incidents | The Findynet Network's and the Eligibility Verification Ecosystem's rules. Others: the Security contact above. |
| Issuance and presentation protocols, interoperability profile | The Findynet Network's interoperability profile. [Section 3.2](#32-sd-jwt-vc-based-encoding) specifies this type's encoding. |
| Trust infrastructure, registration and key rotation | The Findynet Network's rules (its trust registry). [Chapter 5](#5-trust-anchors) specifies how the issuer is found and verified. |
| Complaints and disputes between participants | The Eligibility Verification Ecosystem's and the Findynet Network's dispute resolution. |
| Changes to this Rulebook | [Section 7.3](#73-versions-and-changes) |

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF]. In addition:

- **Educational institution:** a school, college, university or other organisation that admits students to education and keeps records of their enrolment.
- **Enrolled:** registered as a student who is attending or entitled to attend education at the institution, as opposed to, for example, a student whose studies are suspended or who has graduated.
- **Registration period:** the period, such as a semester or an academic year, for which the institution registers a student as enrolled.
- **Study records:** the records of the holder's enrolment kept by the educational institution, or a register that holds those records on behalf of institutions.
- **Findynet Network:** the trust network whose trust registry is the trust anchor of [chapter 5](#5-trust-anchors). Its rules bind its members.
- **Eligibility Verification Ecosystem:** the trust ecosystem, within the Findynet Network, of organisations that issue or accept attestations of a person's eligibility for benefits such as discounts. Its rules bind its participants.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are flat, in the style of the EU PID ([PID Rulebook]): each is a single value that a Relying Party can request on its own, so it can ask for exactly what it needs to decide on a discount and nothing more. `enrolment_status` and `expiry_date` answer the question; the level and type of education let a Relying Party limit a discount to, for example, higher education. The identifying attributes (`sub`, `given_name`, `family_name`, `birthdate`) are optional and exist only so that a Relying Party can link the attestation to the person in front of it ([section 4.3](#43-holder-binding)). The holder's name and date of birth use the names the PID uses, so a Relying Party can compare them with a PID.

An attestation of this type states one fact: the holder is a student at the institution named in it until `expiry_date`. Two values are derived from the study records at the moment of issuance:

- `enrolment_status` is `enrolled` when the study records show the holder as enrolled on the day of issuance. An issuer SHALL NOT issue an attestation of this type to a holder whom its study records don't show as enrolled on that day.
- `expiry_date` is the last day of the registration period for which the study records show the holder as enrolled, plus at most one month ([section 2.2](#22-mandatory-attributes)).

Data types: *string* is a JSON string. *full-date* is a date in the format `YYYY-MM-DD` of [RFC 3339], section 5.6, without a time zone; it is a calendar date in the country of the educational institution. *number* is a JSON number. Names are in the language the institution or the issuer records them in; there are no language variants. `education_level` SHOULD be an [ISCED 2011] level; `education_type` is a code of the issuer's or a national classification ([Annex A](#annex-a-open-issues)).

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA (requirement EAA-5.2.2.1-01).

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `enrolment_status` | The holder's enrolment status. Its only value in this version is `enrolled`. | string | Study records, on the day of issuance | `enrolled` |
| `institution_name` | The name of the educational institution, in the language the institution uses for its official name. | string | Study records | `Example University` |
| `expiry_date` | The last day on which the attestation shows the holder as a student. It SHALL NOT be later than one month after the end of the registration period for which the study records show the holder as enrolled. The month lets the holder keep the status while registering for the next period. | full-date | Study records (the registration period) | `2027-08-31` |
| `issuance_date` | The date on which the issuer checked the enrolment from the study records, normally the date of `iat`. | full-date | The issuer's clock | `2026-10-20` |

### 2.3 Optional attributes

An issuer SHALL include an optional attribute only if its study records hold it, and SHALL NOT fill one with a placeholder value. A Relying Party asks for the identifying ones only to link the attestation to the person in front of it ([section 4.6](#46-data-minimisation)).

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `sub` | Identifier of the holder as a student, such as a learner number in a national register or the institution's student number. It SHOULD be a URI. | string | Study records | `urn:uuid:5b8e2f14-7c3a-4d9e-b1f6-0a2c4e6d8f13` |
| `given_name` | All of the holder's first names, as in the [PID Rulebook]. | string | Study records | `Alexandra Maria` |
| `family_name` | The holder's surname(s), as in the [PID Rulebook]. | string | Study records | `Example` |
| `birthdate` | The holder's date of birth, as in the [PID Rulebook]. | full-date | Study records | `2004-03-14` |
| `institution_id` | A globally unique identifier of the educational institution, such as a URL, a URN or an OID. | string | Study records, or a register of institutions | `https://university.example.com` |
| `institution_code` | The institution's number or code in a national register of educational institutions of `issuing_country`. | string | The national register of institutions | `00042` |
| `education_level` | The level of the education the holder is enrolled in, as a code. It SHOULD be an [ISCED 2011] level, from `0` to `8`, so that Relying Parties in other countries can interpret it. | string | Study records | `6` |
| `education_level_name` | The name of the level in `education_level`, for display. | string | The classification of `education_level` | `Bachelor's or equivalent level` |
| `education_type` | The type or sector of the education the holder is enrolled in, as a code of the issuer's or a national classification. | string | Study records | `higher_education` |
| `education_type_name` | The name of the type in `education_type`, for display. | string | The classification of `education_type` | `Higher education` |
| `programme` | The name of the degree programme or course of study the holder is enrolled in. | string | Study records | `Bachelor of Science in Computer Science` |
| `start_date` | The date on which the holder's current studies at the institution started. It reveals how long the holder has studied. | full-date | Study records | `2024-09-01` |
| `issuing_country` | The country of the educational institution, as an [ISO 3166-1] alpha-2 code. National codes in `institution_code`, `education_level` and `education_type` follow the registers and classifications of this country. | string | Study records | `FI` |

### 2.4 Conditional attributes

- If `education_level` is present, `education_level_name` SHOULD be present, and the other way round. The same applies to `education_type` and `education_type_name`. Wallets show the name; Relying Parties compare the code.
- If `institution_code` is present, `issuing_country` SHALL be present, because the code means nothing without its register.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json` |
| `iss` | The issuer: the URI of the technical service that issues the attestation, not a general URI of the organisation such as its website. It SHALL be that service's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://badges.example.com` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1792476000` |
| `exp` | End of validity ([section 6.1](#61-validity-period)). It SHALL NOT be later than the end of the day of `expiry_date`, and Relying Parties SHALL use `exp`, not `expiry_date`, to decide whether the attestation is valid. | number (seconds since the epoch) | `1819756799` |

`expiry_date` and `issuance_date` repeat `exp` and `iat` as dates because wallets show JWT times poorly and a card template can only show claims.

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-4bSFE0xuUgu9VUmGhtWvMA7U6anY/hjRuD3XYDF6Kns=` |
| `cnf` | The public key the attestation is bound to ([section 4.3](#43-holder-binding)). It SHOULD be present. | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://badges.example.com` |
| `nbf` | Start of validity. | number | `1792476000` |
| `jti` | Identifier of the attestation. | string | `urn:uuid:2e6f9b3c-1a7d-4c58-9e02-7b4d3f8a6c91` |
| `status` | Status information for revocation ([section 6.2](#62-revocation-model)). | object | `{"status_list": {"idx": 731, "uri": "https://badges.example.com/status/1"}}` |

### 2.7 Conditional metadata

None. Every metadata claim is either always present or present at the issuer's choice.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT header `typ` `dc+sd-jwt`. It is issued over [OpenID4VCI] and presented over [OpenID4VP].

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a profile for high-assurance credentials. An attestation of this type is a non-qualified EAA, issued at the level of security of the catalogue record ([section 4.2](#42-identification-of-the-subject)).

The Verifiable Credential Type is:

```text
https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL ([section 7.3](#73-versions-and-changes)). The type metadata's SHA-256 integrity value is `sha256-4bSFE0xuUgu9VUmGhtWvMA7U6anY/hjRuD3XYDF6Kns=`. The earlier versions `credentials/student-status/v1/StudentStatusVCT`, `credentials/student-status/v2/StudentStatusVCT.json` and `credentials/student-status/3.0.0/StudentStatusVCT.json` are superseded. Attestations issued with them stay valid, but this Rulebook doesn't specify them.

Each attribute of chapter 2 is encoded as a top-level claim of the same name, with a JSON string value.

#### Selective disclosure

Following ARB_30, and in line with the `sd` values of the type metadata:

- The claims that identify the holder (`sub`, `given_name`, `family_name` and `birthdate`) SHALL be selectively disclosable. The holder can then prove enrolment without revealing who they are.
- `start_date` SHALL be selectively disclosable. The holder can then prove enrolment without revealing how long they have studied.
- `institution_name`, `institution_id`, `institution_code` and `programme` MAY be selectively disclosable, at the issuer's choice. They reveal where the holder studies, which a Relying Party giving a general student discount doesn't need. Issuers SHOULD make them selectively disclosable.
- `enrolment_status`, `expiry_date`, `issuance_date`, `education_level`, `education_level_name`, `education_type`, `education_type_name` and `issuing_country` SHALL NOT be selectively disclosable (type metadata `sd` `never`). They describe the status rather than the person and are always shown.
- The metadata of sections 2.5 and 2.6 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable, because an attestation identifier lets Relying Parties link presentations.

#### Claims

| Data Identifier | Claim name | Encoding | Reference | Disclosable |
| --- | --- | --- | --- | --- |
| `enrolment_status` | `enrolment_status` | string | Private name (ARB_06b). Only value `enrolled`. `status` is the claim for a status list, so the enrolment has a name of its own. | MUST NOT |
| `institution_name` | `institution_name` | string | Private name (ARB_06b) | MAY |
| `expiry_date` | `expiry_date` | string, `YYYY-MM-DD` | Private name (ARB_06b), the name the PID uses for its own administrative attribute | MUST NOT |
| `issuance_date` | `issuance_date` | string, `YYYY-MM-DD` | Private name (ARB_06b), the name the PID uses for its own administrative attribute | MUST NOT |
| `sub` | `sub` | string | [RFC 7519], section 4.1.2 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `birthdate` | `birthdate` | string, `YYYY-MM-DD` | [OIDC], section 5.1 | MUST |
| `institution_id` | `institution_id` | string | Private name (ARB_06b) | MAY |
| `institution_code` | `institution_code` | string | Private name (ARB_06b) | MAY |
| `education_level` | `education_level` | string | Private name (ARB_06b). [ISCED 2011] level recommended. | MUST NOT |
| `education_level_name` | `education_level_name` | string | Private name (ARB_06b) | MUST NOT |
| `education_type` | `education_type` | string | Private name (ARB_06b) | MUST NOT |
| `education_type_name` | `education_type_name` | string | Private name (ARB_06b) | MUST NOT |
| `programme` | `programme` | string | Private name (ARB_06b) | MAY |
| `start_date` | `start_date` | string, `YYYY-MM-DD` | Private name (ARB_06b) | MUST |
| `issuing_country` | `issuing_country` | string | Private name (ARB_06b), the name the PID uses for its own administrative attribute. [ISO 3166-1] alpha-2. | MUST NOT |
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

Issuers MAY add further claims for their own purposes. Such claims SHALL NOT carry other facts about the holder, such as grades, credits or contact details, SHOULD use collision-resistant names (Public Names as defined in [RFC 7519]) and SHOULD be selectively disclosable. Relying Parties SHALL ignore claims they don't understand.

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

## 4 Attestation issuance and usage

### 4.1 Eligibility

An attestation of this type is issued only to a natural person whom the study records show as enrolled at the educational institution on the day of issuance. Eligibility follows from the study records alone: the institution decides whom it enrols, and issuing the attestation involves no further judgement. A student whose studies are suspended, or who has graduated or left, is not eligible.

### 4.2 Identification of the subject

This Rulebook doesn't require a particular eID means or level of assurance for identifying the person who receives the attestation. Issuers of this type range from institutions that authenticate students with their own login to services that use a national eID ([section 7.4](#74-deviations)). Instead:

- The issuer SHALL authenticate the person in a way that links them to the study records, for example with the institution's own login or with a national eID whose identifier the study records hold. The issuer SHOULD use electronic identification at assurance level substantial or high where it can.
- The issuer SHALL take the attributes of chapter 2 from the study records, never from what the person receiving the attestation enters.
- The issuer SHALL issue the attestation only to the holder themself. This version doesn't define issuing to a guardian or a person authorised to act for the holder ([Annex A](#annex-a-open-issues)).

Because the identification isn't fixed, the catalogue record gives the level of security `iso_18045_basic`.

### 4.3 Holder binding

The main risk is that a holder lets someone else use the attestation to get a discount. Holder binding with a key is therefore recommended, and the catalogue record says `bindingType` `key`:

- An issuer SHOULD bind the attestation to a key of the Wallet Unit with a `cnf` claim. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession). The key doesn't need to be in a certified secure element.
- A holder presenting a key-bound attestation SHALL present it with a Key Binding JWT, as [SD-JWT VC] specifies.
- A Relying Party SHOULD prefer key-bound attestations. It MAY accept an attestation without `cnf`. It SHALL NOT accept a key-bound attestation that is presented without a valid Key Binding JWT.

Issuance without key binding is allowed for wallets that can't hold device-bound credentials, and so that a holder who wants to move between wallets can do so. A key-bound attestation can't be moved, only issued again ([section 4.4](#44-several-attestations-and-re-issuance)). Presentation by someone other than the holder is not intended.

Key binding shows that the attestation is presented from the Wallet Unit it was issued to. It doesn't show that the person presenting it is the student, because issuers aren't required to identify the holder at a particular level ([section 4.2](#42-identification-of-the-subject)). A Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request `given_name` and `family_name`, MAY also request `birthdate`, and SHALL check them against the person's identity in some other way, for example against a PID presented in the same transaction or an identity document the person shows. An attestation without these claims can't be linked to a person in this way. The same check applies to attestations without `cnf`, which are bearer credentials.

An attestation of this type is not cryptographically bound to another attestation, such as a PID: there is no approved method for that yet.

### 4.4 Several attestations and re-issuance

- A holder MAY hold several valid attestations of this type at once, for example in several wallets or from several institutions. An issuer MAY issue a batch of attestations at once, so that presentations can't be linked by the attestation; each then has its own `jti` and `cnf`, and its own status index if it has `status`.
- When the holder asks again, the issuer issues a new attestation from the study records on that day. When the holder registers for a new period, the new attestation has a later `expiry_date`. The issuer doesn't revoke the earlier ones, because they state the same fact for a shorter time.
- When the enrolment ends before `expiry_date`, the issuer SHALL revoke every attestation of the holder from that institution that carries `status` and is still valid ([section 6.3](#63-when-an-attestation-is-revoked)).
- A holder who loses a device obtains a new attestation as above, and MAY ask for the attestations on the lost device to be revoked ([section 6.4](#64-revocation-at-the-holders-request)).

### 4.5 Verification by a Relying Party

In addition to verifying the presentation and the issuer ([section 5.3](#53-verifying-the-issuer)), a Relying Party:

- SHALL check that `vct` is the URL of [section 3.2](#32-sd-jwt-vc-based-encoding) and that `enrolment_status` is `enrolled`;
- SHALL reject an attestation whose `nbf` hasn't come or whose `exp` has passed;
- SHALL check the Key Binding JWT of a key-bound attestation ([section 4.3](#43-holder-binding));
- SHOULD check the status of an attestation that carries `status` ([section 6.5](#65-status-publication));
- MAY refuse an attestation whose `iat` is older than a limit it sets ([section 6.1](#61-validity-period));
- SHALL request identifying attributes, and check them, only when it needs to link the attestation to the person in front of it ([section 4.3](#43-holder-binding)).

A valid attestation lets the Relying Party conclude that the issuer, an entity of the federation of [chapter 5](#5-trust-anchors), found the holder enrolled in the study records on `issuance_date`, for a registration period that ends no earlier than a month before `expiry_date`, and, if its status is valid, hasn't recorded the end of the enrolment since. It doesn't tell whether the issuer is the institution named in `institution_name` or entitled to speak for it ([section 5.2](#52-who-may-issue)), or whether the holder is the student unless the Relying Party has checked that. A Relying Party that needs to know MAY limit the issuers it accepts.

A Relying Party SHALL reject an attestation whose issuer it can't verify ([section 5.3](#53-verifying-the-issuer)). When the status can't be fetched, [section 6.5](#65-status-publication) applies.

### 4.6 Data minimisation

- To grant a student discount, a Relying Party SHOULD request only `enrolment_status` and `expiry_date`, and `education_level` or `education_type` if the discount depends on them. It SHOULD NOT request `institution_name`, `institution_id`, `institution_code`, `programme` or `start_date` unless the discount depends on them.
- To link the attestation to the person in front of it, a Relying Party SHOULD request `given_name` and `family_name`, and `birthdate` if needed, and compare them with a PID or an identity document.
- `sub` can be an identifier in a national register whose processing national law restricts. A Relying Party SHALL request `sub` only when it needs to identify the student uniquely, such as the institution itself, and is entitled to process the identifier.

This Rulebook places no restriction on which Relying Parties may request the attestation.

## 5 Trust anchors

### 5.1 Trust model

Trust in issuers of this attestation type is established with [OpenID Federation]. The trust anchor is `https://findy.trustregistry.eu`.

- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains the key that signs the attestation, identified by the `kid` of the attestation's JWT header. It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

### 5.2 Who may issue

Any entity in the federation of [section 5.1](#51-trust-model) MAY issue attestations of this type. This Rulebook sets no criteria of its own for admitting an issuer: whom the trust anchor admits is decided under the Findynet Network's rules. It doesn't require the issuer to be the educational institution named in the attestation; `iss` and `institution_name` can name different organisations, for example when a service reads a national study register.

A Relying Party therefore can't tell from the trust chain alone that an issuer holds the study records of the institution it names ([Annex A](#annex-a-open-issues)).

If an issuer is removed from the federation, its trust chain no longer resolves, and Relying Parties reject its attestations ([section 5.3](#53-verifying-the-issuer)), including those already issued.

### 5.3 Verifying the issuer

A Relying Party SHALL verify the attestation's signature with a key it has obtained through a valid trust chain from the issuer's Entity Identifier (`iss`) to the trust anchor of [section 5.1](#51-trust-model), and SHALL reject an attestation whose issuer has no valid trust chain.

## 6 Validity and revocation

### 6.1 Validity period

An attestation is valid from `iat`, or from `nbf` if present, until `exp`. `exp` is mandatory ([section 2.5](#25-mandatory-metadata)) and SHALL NOT be later than the end of the day of `expiry_date`, which is at most one month after the end of the registration period ([section 2.2](#22-mandatory-attributes)). An attestation is therefore valid for at most a registration period and a month: a semester or an academic year, as the institution registers its students. That matches how often an enrolment is confirmed, and bounds the use of an attestation that can't be revoked ([section 6.2](#62-revocation-model)).

A Relying Party that needs a more recent proof, for example because it grants a benefit for a long period, MAY refuse an attestation whose `iat` is older than a limit it sets. It SHOULD then tell the holder the limit and why it needs a recent proof, for example in the terms of the benefit and in the message it shows when it refuses an attestation. The holder can then obtain a new attestation from the issuer.

### 6.2 Revocation model

An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. Suspension is not used: a suspended enrolment ends the status, and a new attestation is issued when the studies resume.

An attestation without `status` can't be revoked. An issuer that doesn't use a status list can't withdraw an attestation when the enrolment ends early; its `exp` ([section 6.1](#61-validity-period)) and the age limits Relying Parties may set are then the only limits on its use. [Section 7.4](#74-deviations) explains why this version allows that.

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

### 6.3 When an attestation is revoked

Revocation applies only to attestations that carry `status`. Each deadline counts from the moment the issuer records or learns of the event.

| Event | Action | Decided by | Takes effect within |
| --- | --- | --- | --- |
| The fact the attestation proves ends or changes | Revoke, if the study records no longer show the holder as enrolled before the attestation's `exp`: the holder graduates, suspends their studies or leaves the institution. A change in another attribute, such as the programme, needs no revocation; the issuer MAY issue a new attestation with the changed data. | The educational institution, through its study records | 7 days |
| The attestation was issued with wrong data or to the wrong person | Revoke | The issuer | 3 business days |
| The issuer's signing key is compromised | Revoke every attestation signed with the key; the issuer MAY re-issue them with a new key. Whether or not the attestations carry `status`, the issuer SHALL notify the trust registry of the trust anchor ([section 5.1](#51-trust-model)) within 24 hours. | The issuer | 24 hours |
| The holder asks for revocation | Revoke the attestations the holder names | The issuer, on the holder's request | 3 business days |
| The holder's key or device is lost or compromised | Revoke, on the holder's request ([section 6.4](#64-revocation-at-the-holders-request)) | The issuer, on the holder's request | 3 business days |
| The issuer loses the right to issue this type | No revocation: its attestations fail verification once its trust chain ends ([section 5.2](#52-who-may-issue)). | The trust anchor, under the Findynet Network's rules | When the trust chain ends |

### 6.4 Revocation at the holder's request

The holder MAY ask the issuer to revoke attestations issued to them. An issuer that issues attestations with `status` SHALL provide a channel for that. The holder authenticates as at issuance ([section 4.2](#42-identification-of-the-subject)), which doesn't depend on the lost device. This version doesn't define requests made on the holder's behalf.

Deleting an attestation from a wallet doesn't revoke it.

### 6.5 Status publication

These values apply to attestations that carry `status`.

| Measure | Value |
| --- | --- |
| From a revocation decision to the published status | 24 hours |
| Maximum age of a status list an issuer publishes | 24 hours |
| Maximum age of a status list a Relying Party may rely on | 7 days |

A Relying Party MAY rely on a status list up to 7 days old, based on its own risk assessment and requirements. When it can't fetch the status and holds no list that recent, it decides on its own risk assessment whether to accept the attestation; an attestation of this type is grounds for a discount, not proof of identity.

## 7 Compliance and change

### 7.1 Legal category and applicable law

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Applicable law:** no sector-specific law. National law may restrict processing an identifier from a national register carried in `sub`, and so who may request it ([section 4.6](#46-data-minimisation)).

### 7.2 Catalogue record

The `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

| `SchemaMeta` field | Value | Defined in |
| --- | --- | --- |
| `version` | `0.2.0` | The table of versions |
| `attestationLoS` | `iso_18045_basic` | [Section 4.2](#42-identification-of-the-subject): no particular level of assurance at issuance |
| `bindingType` | `key` | [Section 4.3](#43-holder-binding) |
| `supportedFormats` | `dc+sd-jwt` | [Chapter 3](#3-attestation-encoding) |
| `schemaURIs` | `https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json` | [Section 3.2](#32-sd-jwt-vc-based-encoding) |
| `trustedAuthorities` | `openid_federation`, `https://findy.trustregistry.eu` | [Section 5.1](#51-trust-model) |

### 7.3 Versions and changes

- This Rulebook is versioned *major.minor*. Versions before 1.0 are drafts; 1.0 is the first accepted version. The `version` of the catalogue record is the Rulebook version with a patch number.
- The type metadata is versioned with [Semantic Versioning](https://semver.org/), and each version has its own `vct` URL. A change that existing Relying Parties or wallets would misread needs a new major version: removing or renaming a claim, changing its meaning or encoding, or making an optional claim mandatory. A new optional claim or label needs a new minor version, and a fix to a text a new patch version. Changes to the rules alone, such as a deadline, need only a new Rulebook version.
- Changes are proposed through the contact address above and decided by the Schema Provider. Within the Eligibility Verification Ecosystem they follow the Ecosystem's change process, which sets the notice participants get before a change takes effect.
- Attestations of a superseded type version stay valid and verifiable until they expire or are revoked. Earlier Rulebook versions stay published at their URLs.

### 7.4 Deviations

- **Revocation is optional, unlike in the governing framework.** The Findynet Network's rules require an issuer to revoke attestations after a compromise of its signing key, when the issuing process is found vulnerable, and on the holder's request, unless the attestation is valid for at most 24 hours. This Rulebook lets the issuer leave out `status` ([section 6.2](#62-revocation-model)), and such attestations can't be revoked. The reason: the attestation is used as grounds for a discount and is valid for at most a registration period and a month ([section 6.1](#61-validity-period)), so this version leaves the cost of operating a status list to the issuer's choice. The issuer still notifies the trust registry of a key compromise ([section 6.3](#63-when-an-attestation-is-revoked)), and Relying Parties can limit the age of attestations they accept.
- **Identification below the governing framework's level.** The Findynet Network's rules require electronic identification at assurance level substantial or high at issuance. This Rulebook lets the issuer authenticate the holder in any way that links them to the study records ([section 4.2](#42-identification-of-the-subject)). The reason: educational institutions often authenticate their students with their own login, which doesn't always reach substantial, and the attestation is grounds for a discount, not proof of identity. The catalogue record says `iso_18045_basic` accordingly.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | [ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf) |
| [PID Rulebook] | [EUDI Wallet, PID Rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md) |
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
2. **Who may issue.** Any member of the federation may issue, whatever its relation to the institution ([section 5.2](#52-who-may-issue)). A later version may require the issuer to be the institution or a register that holds its records, or a trust mark may let a Relying Party see from the trust chain that an issuer holds them.
3. **Governing framework documents.** The rules of the Findynet Network and of the Eligibility Verification Ecosystem are not yet published. Section 1.2 will name the documents, their versions and clauses, with links, once they are.
4. **Acting for the holder.** This version defines neither issuing to nor revocation requests from a guardian or a person authorised to act for the holder, such as the parent of a pupil under age ([sections 4.2](#42-identification-of-the-subject) and [6.4](#64-revocation-at-the-holders-request)).

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[ETSI TS 119 472-1]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
[PID Rulebook]: https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md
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
