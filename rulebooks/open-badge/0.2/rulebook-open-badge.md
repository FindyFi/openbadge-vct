# Attestation Rulebook for attestations of type Open Badge

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-02 | Draft, not accepted | First draft. |
| 0.2 | 2026-12-06 | Draft, not accepted | Key rotation and key compromise: the issuer's superior in the federation keeps the history of its signing keys, and a Relying Party checks that the signing key was valid when the attestation was issued ([section 5.2](#52-signing-keys-and-their-history) to [section 5.5](#55-accepted-risk)). The validity of an attestation follows the validity of the achievement ([chapter 6](#6-validity-and-revocation)). The trust anchor is `https://findy.trustregistry.eu`. |

**Schema Provider:** Findynet Cooperative

**Contact and feedback:** [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues)

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Open Badge*: an [Open Badges 3.0] credential (`OpenBadgeCredential`) issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the holder has an achievement, such as a degree, a course, a skill or a certification, as recorded by the issuer.

An Open Badge is a non-qualified electronic attestation of attributes (EAA). Any issuer can issue it. The type doesn't depend on a national register or on a particular kind of educational institution.

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in seven languages and a card template). This Rulebook adds the rules the type metadata can't express: which claims are mandatory, which may or must be selectively disclosable, holder binding, trust and revocation.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of an encoding. Chapter 3 specifies the SD-JWT VC encoding, the only one this version defines. Chapters 4 to 6 cover usage, trust (including the issuer's signing keys) and validity and revocation, and chapter 7 compliance. Annex A lists the open issues of this draft.

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF] and of [Open Badges 3.0]. In addition:

- **Open Badges credential:** an `OpenBadgeCredential` as defined in [Open Badges 3.0], signed or unsigned, from which an attestation of this type is converted.
- **Open Badges term:** a property name defined in [Open Badges 3.0], with the semantics and data type that specification gives it.
- **Signing key:** a key pair whose private key an issuer uses to sign attestations of this type. Its public key is a protocol key in the sense of [OpenID Federation], section 5.2.1, not a Federation Entity Key.
- **Signing period:** the time during which an issuer may sign attestations with a signing key. It starts when the issuer's superior first publishes the key and ends at the key's `exp` in the key history ([section 5.2](#52-signing-keys-and-their-history)).
- **Superior:** the issuer's Immediate Superior in the federation ([OpenID Federation], section 1.2): the Trust Anchor or the Intermediate that issues the Subordinate Statement about the issuer.
- **Key history:** the record of an issuer's signing keys, with their signing periods and revocations, that the superior publishes at its Subordinate Historical Keys endpoint ([Subordinate Historical Keys]).

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are those of an Open Badges credential, under the same names and with the same semantics and data types. An issuer can therefore convert an Open Badges credential mechanically into an attestation of this type. Three Open Badges properties are renamed, because the top level of the attestation describes the holder, as in OpenID Connect:

| Open Badges property | Attribute in this type |
| --- | --- |
| `name` (of the credential) | `credentialName` |
| `description` (of the credential) | `credentialDescription` |
| `image` (of the credential) | `credentialImage` |

The properties of `credentialSubject` become attributes at the top level. `credentialSubject.id` becomes `sub`. The holder's name is carried both as an Open Badges `identifier` and as the OpenID Connect attributes `name`, `given_name` and `family_name`, which the EU PID also uses. A Relying Party can then compare the name with a PID.

JSON-LD properties (`@context`, `type`, in nested objects too) and the Open Badges `proof` are left out. The attestation's own signature replaces the proof.

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA (requirement EAA-5.2.2.1-01).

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

At least one of `sub` and `identifier` ([section 2.3](#23-optional-attributes)) SHALL be present, as [Open Badges 3.0] requires either `credentialSubject.id` or at least one `identifier`. `name`, `given_name` and `family_name` don't satisfy this condition on their own: an issuer that identifies the holder by name SHALL also include the name as an `identifier` with `identityType` `name`.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json` |
| `iss` | The issuer. It SHALL be the issuer's Entity Identifier in the federation of [chapter 5](#5-trust-and-signing-keys). | URI | `https://badges.example.com` |

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=` |
| `cnf` | The public key the attestation is bound to, if the issuer binds it ([chapter 4](#4-attestation-usage)). | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-and-signing-keys). If present, it SHALL equal `iss`. | URI | `https://badges.example.com` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1792108800` |
| `nbf` | Start of validity (Open Badges `validFrom`), see [chapter 6](#6-validity-and-revocation). | number | `1792108800` |
| `exp` | End of validity (Open Badges `validUntil`), see [chapter 6](#6-validity-and-revocation). | number | `1918339200` |
| `jti` | Identifier of the credential (Open Badges `id`). | string | `urn:uuid:7c1d4e2a-9f3b-4a6c-8e5d-2b7f0a913c48` |
| `status` | Status information for revocation ([chapter 6](#6-validity-and-revocation)). | object | `{"status_list": {"idx": 4182, "uri": "https://badges.example.com/status/1"}}` |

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
https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL. The type metadata's SHA-256 integrity value is `sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=`.

Each attribute of chapter 2 is encoded as a top-level claim of the same name. Object and array attributes keep the JSON structure Open Badges gives them, without `type`.

#### Selective disclosure

Following ARB_30:

- The claims that identify the holder (`sub`, `name`, `given_name`, `family_name` and `identifier`) SHALL be selectively disclosable. The holder can then present the achievement without revealing who they are.
- The metadata of sections 2.5 and 2.6 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable, because a credential identifier lets Relying Parties link presentations.
- All other claims MAY be selectively disclosable, at the issuer's choice. This applies to every top-level claim, to every nested property and to every array entry, unless this list says otherwise.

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
| other Open Badges terms | the Open Badges name | as in [Open Badges 3.0] | | MAY |

Issuers MAY add further claims for their own purposes, such as flat text versions of a grade for wallets that show nested claims poorly. Such claims SHOULD use collision-resistant names (Public Names as defined in [RFC 7519]) unless they are Open Badges terms. Relying Parties SHALL ignore claims they don't understand.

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

## 4 Attestation usage

Holder binding is optional, and the catalogue record says `bindingType` `none`.

- An issuer MAY bind the attestation to a key of the Wallet Unit with a `cnf` claim, for example because a wallet refuses unbound credentials. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession).
- A Relying Party SHALL NOT reject an attestation of this type only because it has no `cnf`, or because it is presented without a Key Binding JWT.

The reasons are:

- **Portability.** The holder should be able to move the attestation from one wallet to another. A device-bound attestation can't be moved, only issued again.
- **Presentation by a third party.** The subject isn't always the one who presents the attestation. For example, an employer may present an employee's attestation to an authority as proof that the employee has a skill.
- **Weak grounds for a device key.** Issuers of this type don't necessarily authenticate the holder strongly. For example, an issuer may issue from a study record that the subject shared as a link, and anyone who has the link can obtain the attestation. A device key would then prove possession of a key, not that the holder is the subject.

The subject is identified by the attributes instead. An attestation of this type normally carries the subject's name (`name`, `given_name`, `family_name` and `identifier`), and a Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request those claims and check them against the person's identity in some other way, for example against a PID presented in the same transaction or a physical identity document the person shows. A holder who withholds the name presents a bearer credential, which proves only that some person has the achievement.

This attribute-based binding can't be expressed in the catalogue record: TS11's `bindingType` values `claim`, `key` and `biometric` are forms of cryptographic or biometric binding.

An attestation of this type is not cryptographically bound to another attestation, such as a PID. This Rulebook doesn't use the `cryptographically_bound_to` attribute (ARB_28).

The attestation is meant for presentation to any Relying Party that accepts proof of an achievement, such as an employer, an educational institution or a service giving a benefit to holders of a qualification. This Rulebook places no restriction on which Relying Parties may request it. Prior authentication of the user with a particular eID means isn't required by this Rulebook; it depends on how the issuer establishes the achievement. Accordingly, the catalogue record gives the level of security `iso_18045_basic`.

## 5 Trust and signing keys

### 5.1 Trust anchor and issuers

Trust in issuers of this attestation type is established with [OpenID Federation].

- The trust anchor's Entity Identifier is `https://findy.trustregistry.eu`.
- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains its signing keys that are in their signing period. It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

### 5.2 Signing keys and their history

An attestation of this type can stay valid for decades, while an issuer changes its signing keys every few months. A Relying Party therefore needs to know which keys the issuer was allowed to sign with when it issued the attestation, and whether any of them has been compromised since. The issuer can't be the authority on that, because whoever holds a stolen key can speak for the issuer. The superior records it instead, with [Subordinate Historical Keys], an extension of [OpenID Federation] that this Rulebook requires of every superior of an issuer.

- **Key identifier.** The `kid` of a signing key, and of the attestation's JWT header, SHALL be the key's SHA-256 JWK Thumbprint ([RFC 7638]), base64url-encoded.
- **Registration.** Before signing with a new key, the issuer SHALL have its superior record it. The superior SHALL then publish the key in the `metadata.openid_credential_issuer.jwks` of its Subordinate Statement about the issuer ([OpenID Federation], section 3.1.1), and in the issuer's key history with an `iat` that is the time of publication, never earlier.
- **Signing period.** The key history gives each key an `exp`, the end of its signing period. The issuer SHALL NOT sign with a key outside its signing period. A signing period SHOULD be no longer than six months. A short signing period limits the number of attestations that a key compromise invalidates ([section 5.4](#54-key-compromise)).
- **Rotation.** At the end of a signing period, the issuer SHALL destroy the private key. The issuer SHOULD generate signing keys as non-exportable keys in a hardware security module, so that destroying the key in the module destroys every copy. The superior removes the key from its Subordinate Statement but keeps it in the key history.
- **Retention.** The superior SHALL keep every key in the key history for as long as an attestation signed with it can be valid. For attestations without `exp`, that is indefinitely. A key that ended its signing period stays in the key history unrevoked, so the attestations it signed stay valid.
- **Early retirement.** If the issuer stops using a key before the end of its signing period, it SHALL destroy the private key and tell its superior, which SHALL revoke the key in the key history with `reason` `superseded` and a `revoked_at` that is the time it was told, never earlier.

### 5.3 Verifying an attestation

A Relying Party SHALL accept the signature of an attestation of this type only if all of the following hold. *T* is the attestation's `iat`; if the attestation has no `iat`, the Relying Party SHALL reject it.

1. *T* is not in the future, allowing for clock skew.
2. The Relying Party has a valid trust chain to the trust anchor for the issuer's superior. While the issuer is in the federation, the superior is the issuer of the Subordinate Statement in the issuer's trust chain. The Relying Party SHALL also have a valid trust chain for the issuer in that case. For an issuer that is no longer in the federation, see [section 5.6](#56-issuers-that-leave-the-federation).
3. The Relying Party has a key history for the issuer from the superior's `federation_subordinate_historical_keys_endpoint`, with `sub` equal to the attestation's `iss` and `entity_type` `openid_credential_issuer`, which is valid according to [Subordinate Historical Keys] and has not expired.
4. The key history contains a key whose `kid` is the `kid` of the attestation's JWT header and whose thumbprint matches it, and the attestation's signature verifies with that key.
5. The key was in its signing period at *T*: its `iat` ≤ *T* < its `exp`.
6. The key is not revoked with `reason` `compromised`, whatever its `revoked_at` and whatever *T* is.
7. If the key is revoked with any other reason, *T* is earlier than its `revoked_at`.

After that, the Relying Party checks `nbf`, `exp` and `status` ([chapter 6](#6-validity-and-revocation)). A status list token ([Token Status List]) is verified in the same way, with its own `iat` as *T*.

The Relying Party SHALL NOT use a key history after its `exp`. It MAY cache one until then. A Relying Party that may later have to show why it accepted an attestation SHOULD keep the key history it used: a later key history can revoke a key, and with it the attestation.

A wallet MAY verify attestations of this type in the same way, for example to warn the holder that an attestation was signed with a compromised key.

### 5.4 Key compromise

- An issuer that suspects that the private key of a signing key has been disclosed SHALL tell its superior without delay. So SHALL an issuer that can't show that a key it retired was destroyed.
- The superior SHALL then revoke the key in the key history with `reason` `compromised`. The superior MAY also do so on its own findings, for example after a security incident at the issuer.
- A key revoked as `compromised` invalidates every attestation signed with it, including those issued before the compromise ([section 5.3](#53-verifying-an-attestation), step 6). An attestation's `iat` is set by whoever holds the key, so a forger could otherwise backdate.
- The issuer SHOULD then issue the holders of those attestations new ones, signed with a new key. Because this type is usually issued without holder binding and without a refresh token, that normally means contacting the holders.

### 5.5 Accepted risk

An attacker who obtains a private signing key can sign attestations with an `iat` within that key's signing period, and a Relying Party will accept them until the key is revoked as compromised. Step 5 of [section 5.3](#53-verifying-an-attestation) can't prevent this, because the attacker chooses the `iat`.

The rules of this chapter limit the risk in three ways. Destroying a key at the end of its signing period means a retired key can't be stolen later. Revocation as `compromised` stops a known theft, for past and future attestations alike. Short signing periods limit how many genuine attestations a revocation invalidates. What remains is a theft that is never discovered: its forgeries stay acceptable for as long as the key history lists the key.

The alternatives were considered. Short-lived attestations that the wallet refreshes keep the risk to the lifetime of one attestation, but conflict with portability and presentation by a third party ([chapter 4](#4-attestation-usage)) and end with the issuer. A trusted timestamp at issuance would prove *T*, but needs a timestamp authority for every issuance, and compact SD-JWT VC can't carry one. This Rulebook accepts the remaining risk in exchange for attestations that stay valid as long as the achievement does.

### 5.6 Issuers that leave the federation

An achievement stays valid when its issuer closes down, merges or leaves the federation, and so do the attestations of it.

- An issuer that leaves the federation in good standing SHALL destroy its private signing keys. Its superior SHALL end the signing periods of its keys that are still in their signing period, by revoking them with `reason` `superseded` and a `revoked_at` at the time of leaving, and SHALL keep serving the key history with `subordinate_status` `former` ([Subordinate Historical Keys]).
- If the superior removes the issuer from the federation, for example for issuing attestations it shouldn't have, the superior decides whether the attestations it already issued remain trustworthy. If not, it SHALL revoke the issuer's keys as `compromised`.
- An Intermediate that leaves the federation, or stops serving the key history of a former subordinate, SHALL hand the key history over to its own superior, which then serves it. The trust anchor serves the key histories that reach it.
- For an issuer that has no valid trust chain, a Relying Party SHALL query the key history at its last known superior if that has a valid trust chain, and otherwise at the trust anchor. It SHALL then apply steps 1 and 3 to 7 of [section 5.3](#53-verifying-an-attestation) and require `subordinate_status` `former` in the key history.

## 6 Validity and revocation

The validity of an attestation of this type is the validity of the achievement: `nbf` and `exp` are the Open Badges `validFrom` and `validUntil` ([section 2.6](#26-optional-metadata)). Many achievements, such as degrees, don't expire, and an attestation of them is issued without `exp`.

- An issuer SHALL NOT give an attestation an `exp` later than the end of the achievement's validity.
- An issuer SHOULD give the attestation an `exp` equal to the end of the achievement's validity, and no `exp` if the achievement doesn't expire. An issuer MAY give an earlier `exp`, for example because it refreshes its attestations regularly, but that is the exception: the attestation then doesn't show how long the achievement is valid.
- An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. If it does, a Relying Party SHOULD check the status before accepting the attestation.

Key rotation doesn't shorten the validity of an attestation ([section 5.2](#52-signing-keys-and-their-history)).

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

## 7 Compliance

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Format:** SD-JWT VC ([SD-JWT VC]), issued over [OpenID4VCI] and presented over [OpenID4VP].
- **Data model:** [Open Badges 3.0] (1EdTech).
- **Trust model:** [OpenID Federation], with the key history of [Subordinate Historical Keys].
- **Catalogue record:** the `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | [ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf) |
| [Open Badges 3.0] | [1EdTech Open Badges Specification 3.0](https://www.imsglobal.org/spec/ob/v3p0) |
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

1. **Key history extension.** [Section 5.2](#52-signing-keys-and-their-history) relies on [Subordinate Historical Keys], drafted with this Rulebook and not yet an OpenID Foundation specification. The plan is to propose it to the OpenID Connect Working Group, next to the Subordinate Events and Extended Subordinate Listing drafts. Until then, every superior of an issuer in this federation has to implement it.
2. **Validity of the achievement in the attestation.** An issuer that gives an attestation an earlier `exp` than the achievement's `validUntil` ([chapter 6](#6-validity-and-revocation)) has no claim to carry `validUntil` itself. A minor version of the type metadata could add optional `validFrom` and `validUntil` claims.

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[ETSI TS 119 472-1]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[Open Badges 3.0]: https://www.imsglobal.org/spec/ob/v3p0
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
