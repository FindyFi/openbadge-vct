# Open Badges as SD-JWT VCs

This repository publishes SD-JWT VC Type Metadata for issuing [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0) credentials as [IETF SD-JWT VCs](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) (`dc+sd-jwt`). With it you can issue a badge to EUDI and other OpenID4VC wallets that don't process JSON-LD. Any issuer can use this `vct`:

```text
https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json
```

Wallets fetch the type metadata from that URL. It gives the credential's name and colours, labels for the claims in English, Finnish, German, Spanish, French, Dutch and Swedish, and an [SVG card template](#card-template). It replaces [v1, v2 and v3](#versions), which stay valid for credentials already issued.

The repository also publishes a separate type for a [student status](#student-status): proof that someone is enrolled at an educational institution.

## Issuing a badge

1. Turn your `OpenBadgeCredential` into flat JSON claims ([mapping](#claims)).
2. Sign them as an SD-JWT with `"typ": "dc+sd-jwt"` and `"vct"` set to the URL above ([example](#example-credential)).
3. Publish your signing key at `https://<your issuer>/.well-known/jwt-vc-issuer` ([example](#issuer-key)).
4. Offer the credential over [OpenID4VCI](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) with a `dc+sd-jwt` credential configuration ([example](#openid4vci-issuer-metadata)).

## Claims

The claims are the `OpenBadgeCredential` as plain JSON. Property names and value formats are the ones Open Badges 3.0 uses, so you can convert the credential mechanically:

| Open Badges 3.0 | SD-JWT VC claim |
| --- | --- |
| `@context`, `type` (everywhere, also in nested objects), `proof` | left out |
| `id` | `jti` (optional) |
| `issuer` | `iss`: the URL of the signing issuer. Also `issuer` (optional), the issuer's `Profile`, whose `id` is `iss` |
| `validFrom`, `validUntil` | `nbf`, `exp` (optional) |
| `credentialStatus` | `status` (optional), for example an [IETF Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) entry |
| `name`, `description`, `image` | `credentialName`, `credentialDescription`, `credentialImage` (optional) |
| other credential properties: `awardedDate`, `evidence`, `endorsement`, … | top-level claims of the same name |
| `credentialSubject.id` | `sub` (optional) |
| other `credentialSubject` properties: `achievement`, `source`, `result`, `creditsEarned`, `activityStartDate`, `activityEndDate`, `term`, `identifier`, `image`, `role`, … | top-level claims of the same name |
| the holder's name (an `identifier` with `identityType: name`) | also `name`, `given_name` and `family_name` (optional) |

`achievement` is the only required claim, and the type metadata marks it `mandatory`.

The credential's `name`, `description` and `image` are renamed because the top level of an SD-JWT VC describes the holder: `name` is the holder's full name, as in OpenID Connect, and `image` is `credentialSubject.image`.

`name`, `given_name` and `family_name` are the holder's name, as the OpenID Connect claims of the same name and the EU PID in SD-JWT VC use them: `name` is the full name, `given_name` holds all first names, and `family_name` the surname. A verifier can then compare them with a PID, and wallets that don't show nested claims (such as `identifier[].identityHash`) still show the name. Keep `identifier` too, for wallets and verifiers that read Open Badges.

Three organisations can appear in a badge, each an Open Badges `Profile` without `type`:

| Claim | Who | Example |
| --- | --- | --- |
| `issuer` | issued the credential, the same party as `iss` | a badge service |
| `source` | assessed the achievement on behalf of the issuer | the university that recorded the degree |
| `achievement.creator` | defined the achievement, if not the issuer | a certification body |

`issuer` is optional: wallets name the issuer from `iss` and the issuer's metadata. Include it to carry what those don't, such as endorsements. When converting back to Open Badges without it, build the `Profile` from `iss`.

Copy `endorsement` and `endorsementJwt` (in `issuer`, `source`, `achievement` or at the top level) unchanged from the Open Badges credential, with their `@context`, `type` and `proof`. They are signed by the endorser, and the signatures break if you change them. SD-JWT VC verifiers don't check them by default.

Holder binding (`cnf`) is up to you. Use it if verifiers should be able to check that the person presenting the badge is the one it was issued to.

You decide which claims are selectively disclosable. The example makes every top-level claim disclosable, so the holder can, for example, show the `achievement` without their `sub`, their name or `creditsEarned`.

## Card template

Wallets that support SVG templates show the badge as a card drawn from [`templates/svg/OpenBadge_v3.svg`](templates/svg/OpenBadge_v3.svg). The template has no fixed text, so one file serves every language. The wallet fills in these claims:

| Placeholder | Claim |
| --- | --- |
| `{{achievement_name}}` | `achievement.name` |
| `{{field_of_study}}` | `achievement.fieldOfStudy` |
| `{{source_name}}` | `source.name` |
| `{{awarded_date}}` | `awardedDate` (only the date part is shown) |

Long names wrap onto several lines in wallets that render HTML inside SVG (`foreignObject`). Other wallets show each name on one line, cut off at the edge of the card.

The medal shows a star, not the badge image: SD-JWT VC allows placeholders only in text, not in attributes such as an image's `href`.

## Example credential

All of the example files are in [`examples/`](examples/). The badge, written as claims before signing, is [`openbadge-claims.json`](examples/sd-jwt-vc/openbadge-claims.json):

```json
{
  "vct": "https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json",
  "vct#integrity": "sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=",
  "jti": "urn:uuid:7c1d4e2a-9f3b-4a6c-8e5d-2b7f0a913c48",
  "status": {
    "status_list": { "idx": 4182, "uri": "https://badges.example.com/status/1" }
  },
  "sub": "urn:uuid:3f9a2c7e-5b1d-4e8f-a6c4-0d2e7b9f1a35",
  "name": "Alexandra Maria Example",
  "given_name": "Alexandra Maria",
  "family_name": "Example",
  "identifier": [
    { "hashed": false, "identityType": "name", "identityHash": "Alexandra Maria Example" }
  ],
  "credentialName": "Bachelor of Science, Example University",
  "credentialDescription": "Bachelor's degree in computer science from Example University.",
  "credentialImage": {
    "id": "https://badges.example.com/images/bachelor-degree.png",
    "caption": "Bachelor's degree badge"
  },
  "awardedDate": "2026-06-12T00:00:00Z",
  "issuer": {
    "id": "https://badges.example.com",
    "name": "Example Badges",
    "url": "https://badges.example.com"
  },
  "source": {
    "id": "https://university.example.com",
    "name": "Example University",
    "url": "https://university.example.com",
    "otherIdentifier": [
      { "identifier": "00042", "identifierType": "identifier" }
    ]
  },
  "achievement": {
    "id": "urn:uuid:a4e6c2b8-1d3f-4b5a-9c7e-6f8d0a2b4c19",
    "achievementType": "BachelorDegree",
    "name": "Bachelor of Science",
    "description": "First-cycle degree in computer science (180 ECTS credits).",
    "fieldOfStudy": "Computer Science",
    "creditsAvailable": 180,
    "criteria": {
      "narrative": "Complete 180 ECTS credits of studies, including a bachelor's thesis."
    }
  },
  "creditsEarned": 180,
  "activityStartDate": "2023-09-01T00:00:00Z",
  "activityEndDate": "2026-05-31T00:00:00Z"
}
```

The issuer signs it as an SD-JWT. The JWT header ([`openbadge-header.json`](examples/sd-jwt-vc/openbadge-header.json)) names the key from the issuer's `jwt-vc-issuer` metadata. The `kid` is the key's JWK thumbprint ([RFC 7638](https://www.rfc-editor.org/rfc/rfc7638)), as [Rulebook 0.3](rulebooks/open-badge/0.3/rulebook-open-badge.md) requires:

```json
{
  "alg": "ES256",
  "typ": "dc+sd-jwt",
  "kid": "d4K4jj-G7CQfVukEykKqrboF8mQJdh-lSqRyedIxmXs"
}
```

The JWT payload ([`openbadge-payload.json`](examples/sd-jwt-vc/openbadge-payload.json)) keeps `iss`, `iat`, `vct`, `vct#integrity`, `status` and `cnf` visible. The other claims are replaced with digests in `_sd`:

```json
{
  "iss": "https://badges.example.com",
  "iat": 1792108800,
  "vct": "https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json",
  "vct#integrity": "sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=",
  "status": {
    "status_list": { "idx": 4182, "uri": "https://badges.example.com/status/1" }
  },
  "cnf": {
    "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" }
  },
  "_sd": ["-nMcJ-5j0gTM…", "2PFy9Xbo8TVQ…", "…"],
  "_sd_alg": "sha-256"
}
```

Each disclosure ([`openbadge-disclosures.json`](examples/sd-jwt-vc/openbadge-disclosures.json)) is a base64url-encoded `[salt, name, value]` array:

```json
["fBOxyfLnT5eCZdGMsxRDdA", "achievement", { "id": "urn:uuid:a4e6c2b8-…", "achievementType": "BachelorDegree", … }]
```

The issued credential, [`openbadge.sd-jwt`](examples/sd-jwt-vc/openbadge.sd-jwt), is the signed JWT followed by the disclosures, each one after a `~`:

```text
eyJhbGciOiJFUzI1NiIsInR5cCI6ImRjK3NkLWp3dCIsImtpZCI6ImJhZGdlLXNpZ25pbmcta2V5LTEifQ.eyJpc3Mi…~WyJkeGNTTnVv…~…~
```

You can paste it into [sdjwt.info](https://www.sdjwt.info/) to decode it.

### Issuer key

Wallets and verifiers find the key that signed the credential at `https://badges.example.com/.well-known/jwt-vc-issuer` ([`jwt-vc-issuer.json`](examples/jwt-vc-issuer.json)):

```json
{
  "issuer": "https://badges.example.com",
  "jwks": {
    "keys": [
      { "kty": "EC", "crv": "P-256", "x": "…", "y": "…", "kid": "d4K4jj-G7CQfVukEykKqrboF8mQJdh-lSqRyedIxmXs", "use": "sig", "alg": "ES256" }
    ]
  }
}
```

You can sign with an X.509 certificate chain (`x5c` in the header) instead, or establish trust in the issuer with [OpenID Federation](https://openid.net/specs/openid-federation-1_0.html) (a `trust_chain` header). The type metadata doesn't depend on which you use.

## OpenID4VCI issuer metadata

Advertise the credential in `/.well-known/openid-credential-issuer` with a `dc+sd-jwt` configuration that names the `vct` ([`openid-credential-issuer.json`](examples/openid-credential-issuer.json)):

```json
"credential_configurations_supported": {
  "OpenBadge_dc+sd-jwt": {
    "format": "dc+sd-jwt",
    "vct": "https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json",
    "vct#integrity": "sha256-5ly55E6vp4/w/5vp6LGye7SsRKqa28lMllwKGNQxMdM=",
    "scope": "OpenBadge",
    "cryptographic_binding_methods_supported": ["jwk"],
    "credential_signing_alg_values_supported": ["ES256"],
    "proof_types_supported": {
      "jwt": { "proof_signing_alg_values_supported": ["ES256"] }
    },
    "credential_metadata": {
      "display": [{ "locale": "en", "name": "Open Badge", "background_color": "#1f3a5f", "text_color": "#ffffff" }],
      "claims": [
        { "path": ["achievement", "name"], "mandatory": true, "display": [{ "locale": "en", "name": "Achievement name" }] },
        …
      ]
    }
  }
}
```

The type metadata already carries display information in seven languages. In `credential_metadata`, add only what your wallets need, or what's specific to your badges, such as your own colours or logo.

## Requesting a badge

Verifiers can ask for a badge over [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) with a [DCQL](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-digital-credentials-query-l) query ([`dcql-query.json`](examples/dcql-query.json)). This one asks for any bachelor's degree badge:

```json
{
  "credentials": [
    {
      "id": "badge",
      "format": "dc+sd-jwt",
      "meta": {
        "vct_values": ["https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json"]
      },
      "claims": [
        { "path": ["achievement", "name"] },
        { "path": ["achievement", "achievementType"], "values": ["BachelorDegree"] },
        { "path": ["source", "name"] },
        { "path": ["awardedDate"] }
      ]
    }
  ]
}
```

## Student status

A student status says that the holder is enrolled as a student at an educational institution, according to the issuer's study records. The issuer can be the institution itself or a service that reads a study register. It is a type of its own, not an Open Badge, with flat claims in the style of the [EU PID](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog), so a verifier such as a shop giving a student discount can ask for exactly what it needs:

```text
https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json
```

The type metadata gives the name and description in the same seven languages, labels for every claim, hot pink and navy colours, and a [card template](templates/svg/StudentStatus_v1.svg). The `sd` column is the type metadata's `sd`: `allowed` claims can be selectively disclosed, `never` claims are always shown. A verifier can then check that the holder is enrolled at bachelor's level until August 2027 without learning who they are or where they study.

| Claim | Example | `sd` |
| --- | --- | --- |
| `sub` | `urn:uuid:5b8e2f14-7c3a-4d9e-b1f6-0a2c4e6d8f13` (the student's identifier) | `allowed` |
| `given_name`, `family_name` | `Alexandra Maria`, `Example` | `allowed` |
| `birthdate` | `2004-03-14` | `allowed` |
| `enrolment_status` | `enrolled`, the only value (mandatory) | `never` |
| `institution_name` | `Example University` (mandatory) | `allowed` |
| `institution_id` | `https://university.example.com` (a URL, URN or other identifier of the institution) | `allowed` |
| `institution_code` | `00042` (the institution's number in a national register) | `allowed` |
| `education_level`, `education_level_name` | `6`, `Bachelor's or equivalent level` (here [ISCED 2011](https://uis.unesco.org/en/topic/international-standard-classification-education-isced); a national classification also works) | `never` |
| `education_type`, `education_type_name` | `higher_education`, `Higher education` | `never` |
| `programme` | `Bachelor of Science in Computer Science` | `allowed` |
| `start_date` | `2024-09-01` | `allowed` |
| `expiry_date` | `2027-08-31` (mandatory) | `never` |
| `issuance_date` | `2026-10-20`, the date the status was checked (mandatory) | `never` |
| `issuing_country` | `FI` (ISO 3166-1 alpha-2) | `never` |

Leave out a claim the record doesn't have. `iss`, `iat`, `exp`, `cnf` and `vct` are visible as usual. `expiry_date` and `issuance_date` repeat `exp` and `iat` as dates, because wallets show JWT times poorly and a card can only show claims; `exp` is the one that counts. `status` is the SD-JWT VC claim for a status list, so the enrolment is `enrolment_status`.

The card shows these claims and no fixed text. The expiry date is shown beside an hourglass:

| Placeholder | Claim |
| --- | --- |
| `{{institution_name}}` | `institution_name` |
| `{{given_name}}` `{{family_name}}` | `given_name`, `family_name` |
| `{{birthdate}}` | `birthdate` |
| `{{education_level_name}}` | `education_level_name` |
| `{{programme}}` | `programme` |
| `{{expiry_date}}` | `expiry_date` |

Issue it like a badge: sign the claims as a `dc+sd-jwt` with the `vct` above, and offer it with its own credential configuration. The examples are [`student-status-claims.json`](examples/sd-jwt-vc/student-status-claims.json), the signed [`student-status.sd-jwt`](examples/sd-jwt-vc/student-status.sd-jwt), the `StudentStatusSdJwtVc` configuration in [`openid-credential-issuer.json`](examples/openid-credential-issuer.json), and a DCQL query that asks only for the status, the level and the expiry date ([`dcql-query-student-status.json`](examples/dcql-query-student-status.json)). Pin the type metadata with `vct#integrity`, as the examples do.

## Attestation rulebooks

Draft Attestation Rulebooks specify the two types as attestation types for EUDI Wallets, following the [EU rulebook template](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/tree/main/template). They set the rules the type metadata can't express: which claims must or may be selectively disclosable, holder binding, trust through OpenID Federation, and revocation. Each has a matching machine-readable `schema-meta.json` record for a catalogue of attestations ([EC TS11](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md), section 4.3).

| Type | Rulebook | Record |
| --- | --- | --- |
| Open Badge 4.0.0 | [0.3](rulebooks/open-badge/0.3/rulebook-open-badge.md) ([0.2](rulebooks/open-badge/0.2/rulebook-open-badge.md), [0.1](rulebooks/open-badge/0.1/rulebook-open-badge.md)) | [`schema-meta.json`](rulebooks/open-badge/0.3/schema-meta.json) |
| Student status 3.1.0 | [0.2](rulebooks/student-status/0.2/rulebook-student-status.md) ([0.1](rulebooks/student-status/0.1/rulebook-student-status.md)) | [`schema-meta.json`](rulebooks/student-status/0.2/schema-meta.json) |

An Open Badge can stay valid for decades while its issuer changes signing keys every few months. Since 0.2, the rulebook therefore has the issuer's superior in the federation keep the history of the issuer's signing keys, so that a Relying Party can check that a key was in use when an attestation was issued and hasn't been compromised since. The history is published at an endpoint defined in a draft extension of OpenID Federation, [Subordinate Historical Keys](specs/openid-federation-subordinate-historical-keys-1_0.md), which we intend to propose to the OpenID Connect Working Group.

## Regenerating the examples

`scripts/generate_examples.py` signs each `*-claims.json` in `examples/sd-jwt-vc/` with a new ES256 key and rewrites the other files in `examples/`. The claims that the type metadata marks `"sd": "never"` stay visible; the others become disclosures. It needs `pip install cryptography`.

```sh
python3 scripts/generate_examples.py
```

## Versions

Versions follow [Semantic Versioning](https://semver.org/) from Open Badge 4.0.0 and Student status 3.0.0 on: a change that existing credentials or wallets can't handle raises the major version, a new optional claim or label the minor version, and a fix to a text the patch version. Earlier versions are numbered v1, v2, v3.

A published version doesn't change. Changes are published as a new version under a new URL, and CI checks that each released version (git tag `v4.0.0`, … for the Open Badge, `student-status-v3.0.0`, … for the student status; `v1`, `student-status-v1`, … for the earlier ones) is unchanged.

| Version | `vct` | Changes |
| --- | --- | --- |
| 4.0.0 | `https://openbadge.digicredential.eu/credentials/4.0.0/OpenBadgeVCT.json` | The same as v3, under a SemVer URL. |
| v3 | `https://openbadge.digicredential.eu/credentials/v3/OpenBadgeVCT.json` | The holder's full name is `name`, and the credential's name, description and image are `credentialName`, `credentialDescription` and `credentialImage`. New `issuer` and `source` claims. The card shows `source.name` and no badge image. `achievement` is mandatory. Served as `application/json`. |
| v2 | `https://openbadge.digicredential.eu/credentials/v2/OpenBadgeVCT` | Labels for `identifier`, `identifier[].identityHash`, `given_name` and `family_name`. Otherwise the same as v1, including the card template. |
| v1 | `https://openbadge.digicredential.eu/credentials/v1/OpenBadgeVCT` | First version. Still valid for credentials issued with it. |
| Student status 3.1.0 | `https://openbadge.digicredential.eu/credentials/student-status/3.1.0/StudentStatusVCT.json` | `start_date` can be selectively disclosed (`sd` `allowed`), so a student can prove enrolment without revealing how long they have studied. Otherwise the same as 3.0.0. |
| Student status 3.0.0 | `https://openbadge.digicredential.eu/credentials/student-status/3.0.0/StudentStatusVCT.json` | The same as Student status v2, under a SemVer URL. |
| Student status v2 | `https://openbadge.digicredential.eu/credentials/student-status/v2/StudentStatusVCT.json` | For any issuer: the descriptions don't name a national register, and the `institution_id` label doesn't say OID. Served as `application/json`. Otherwise the same as v1, including the card template. |
| Student status v1 | `https://openbadge.digicredential.eu/credentials/student-status/v1/StudentStatusVCT` | First version. |

Issue new Open Badges with 4.0.0 and new student statuses with Student status 3.1.0.
