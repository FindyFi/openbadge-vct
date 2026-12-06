# OpenID Federation Subordinate Historical Keys 1.0 – draft 00

| | |
| --- | --- |
| **Status** | Individual draft, proposed for the OpenID Connect Working Group. Not an OpenID Foundation specification. |
| **Date** | 2026-12-06 |
| **Editor** | Samuel Rinnetmäki (Findynet Cooperative) |
| **Feedback** | [github.com/FindyFi/openbadge-vct/issues](https://github.com/FindyFi/openbadge-vct/issues) |
| **Depends on** | [OpenID Federation] 1.0 (17 February 2026) |

## Abstract

This specification lets a Trust Anchor or an Intermediate publish, about each of its Immediate Subordinates, the history of the keys that the subordinate uses in protocols, such as the keys an OpenID4VCI Credential Issuer signs credentials with. For every key it records the period in which the subordinate was allowed to sign with it and whether it has been revoked, and why. A verifier can then check a signature made long ago: whether the key was in its signing period at the time the signed object claims, and whether the key has since been found compromised. The response is signed by the superior, not by the subordinate.

## 1 Introduction

Some signed objects outlive the keys that signed them. A diploma issued as a verifiable credential stays valid for decades, while its issuer rotates its signing keys every few months. Once an issuer drops a key from its metadata, a verifier using [OpenID Federation] can no longer find it, and every credential the key signed fails verification.

[OpenID Federation], section 8.7, solves this for Federation Entity Keys: each entity MAY publish its own expired and revoked keys at its Federation Historical Keys endpoint. That endpoint doesn't cover protocol keys, which are conveyed in Entity Type metadata ([OpenID Federation], section 5.2.1), and the entity vouches for itself: after a key compromise, the attacker can speak for the entity.

This specification moves the same record one level up. The superior, which already attests a subordinate's protocol keys when it includes them in the `metadata` of its Subordinate Statement ([OpenID Federation], sections 3.1.1 and 8.7.4), also keeps their history and publishes it, signed with its own Federation Entity Key. It reuses the key members and revocation reasons of [OpenID Federation], section 8.7.

### 1.1 Requirements notation

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

### 1.2 Terminology

This specification uses the terms of [OpenID Federation], including Entity, Entity Identifier, Entity Type, Federation Entity Key, Immediate Superior, Immediate Subordinate, Intermediate, Subordinate Statement and Trust Anchor. In addition:

- **Protocol Key:** a key in the `jwks`, `jwks_uri` or `signed_jwks_uri` of an Entity Type's metadata, used in a protocol other than OpenID Federation.
- **Signing Period:** the time interval in which the subject is allowed to sign with a Protocol Key, from the key's `iat` (inclusive) to its `exp` (exclusive).
- **Key History:** the record of a subject's Protocol Keys for one Entity Type, with their Signing Periods and revocations, as published by the endpoint defined in [section 3](#3-subordinate-historical-keys-endpoint).
- **Claimed Signing Time:** the time at which a signed object says it was signed, such as the `iat` of a JWT. It is chosen by whoever holds the key, so it is a claim, not evidence.
- **Former Subordinate:** an entity that was an Immediate Subordinate of the responder, or of a subordinate of the responder that handed its Key History over ([section 5](#5-former-subordinates)), and no longer is.

## 2 Recording Protocol Keys

A superior that publishes a Key History for a subject:

- MUST record a Protocol Key before or when it first publishes the key in a Subordinate Statement about the subject, and MUST set the key's `iat` to the time of that publication, never earlier. The superior is the clock of the Key History: a subject can't register a key retroactively.
- MUST set the key's `exp` to the end of the Signing Period. It MAY move the `exp` of a key later while the key is in its Signing Period, and MUST NOT change it after it has passed. To end a Signing Period early, it revokes the key.
- MUST NOT remove a key from the Key History. A trust framework says how long keys are kept; for objects that don't expire, that is indefinitely.
- MUST record a revocation with a `revoked` member ([OpenID Federation], section 8.7.2) and MUST NOT remove or change a revocation, except to change its `reason` to `compromised`. A key can be revoked as `compromised` at any time, also after its Signing Period has ended ([OpenID Federation], section 8.7).
- SHOULD include in a Subordinate Statement only those Protocol Keys that are in their Signing Period and not revoked.

How the subject asks its superior to record a key, and how it reports a compromise, is out of scope. A trust framework defines it.

## 3 Subordinate Historical Keys endpoint

### 3.1 Endpoint location

The endpoint is published in the `federation_entity` metadata of a Trust Anchor or an Intermediate:

- `federation_subordinate_historical_keys_endpoint`: OPTIONAL. URL of the endpoint. It MUST use the `https` scheme and MUST NOT contain a fragment component. It MAY contain a query component.

Client authentication, the HTTP methods and the passing of parameters follow [OpenID Federation], section 8.8, for the endpoint name `federation_subordinate_historical_keys_endpoint`, and the metadata parameter `federation_subordinate_historical_keys_endpoint_auth_methods`.

### 3.2 Request

An HTTP GET request with the following query parameters:

- `sub`: REQUIRED. The Entity Identifier of the subject.
- `entity_type`: REQUIRED. The Entity Type Identifier whose Protocol Keys are requested, such as `openid_credential_issuer`.

```
GET /subordinate_historical_keys?sub=https%3A%2F%2Fbadges.example.com&entity_type=openid_credential_issuer HTTP/1.1
Host: ta.example.org
```

A new endpoint is defined, rather than a parameter on the fetch endpoint, because an entity ignores request parameters it doesn't understand ([OpenID Federation], section 8): a verifier asking an unaware fetch endpoint for history would silently get the current Subordinate Statement.

### 3.3 Response

A successful response MUST use the HTTP status code 200 and the content type `application/subordinate-historical-keys+jwt`. It is a JWT signed with a Federation Entity Key of the responder. Its `typ` header parameter MUST be `subordinate-historical-keys+jwt`, and a verifier MUST reject a response with another or no `typ`. The `kid` header parameter is REQUIRED.

The distinct `typ` prevents confusion with a Federation Historical Keys response (`jwk-set+jwt`), which lists the responder's own Federation Entity Keys.

The JWT has these claims:

- `iss`: REQUIRED. The Entity Identifier of the responder.
- `sub`: REQUIRED. The Entity Identifier of the subject.
- `entity_type`: REQUIRED. The Entity Type Identifier of the request.
- `iat`: REQUIRED. When the response was issued.
- `exp`: REQUIRED. After this time the response MUST NOT be used. It bounds how long a verifier can go on accepting a key after its revocation, so it SHOULD be short; a day or less is RECOMMENDED.
- `subordinate_status`: REQUIRED. `active` if the subject is an Immediate Subordinate of the responder, `former` if it is a Former Subordinate.
- `keys`: REQUIRED. An array of JWKs, each with these members in addition to the key's own:
  - `kid`: REQUIRED. The key's SHA-256 JWK Thumbprint ([RFC 7638]). A verifier MUST check that it matches the key.
  - `iat`: REQUIRED. Start of the Signing Period.
  - `exp`: REQUIRED. End of the Signing Period.
  - `revoked`: OPTIONAL. As in [OpenID Federation], section 8.7.2: `revoked_at` (REQUIRED) and `reason` (OPTIONAL, one of the reasons of section 8.7.3 or one a trust framework defines).

Unlike [OpenID Federation], section 8.7, the `exp` of a key here ends its Signing Period, not its validity: signatures made in the Signing Period stay verifiable after it ([section 4](#4-verifying-a-signature)).

If the responder doesn't know the subject, it responds with the error `not_found`, and if it doesn't keep a Key History for the Entity Type, with `invalid_request` ([OpenID Federation], section 8.9).

### 3.4 Example

A credential issuer used one key from January to June 2026 and rotated to a second, which was found compromised on 5 December 2026. A third key replaced it that day.

```json
{
  "typ": "subordinate-historical-keys+jwt",
  "alg": "ES256",
  "kid": "<the Trust Anchor's Federation Entity Key>"
}
.
{
  "iss": "https://ta.example.org",
  "sub": "https://badges.example.com",
  "entity_type": "openid_credential_issuer",
  "iat": 1796515200,
  "exp": 1796601600,
  "subordinate_status": "active",
  "keys": [
    {
      "kty": "EC",
      "crv": "P-256",
      "kid": "k0eQ67MDNDGbMheiE8vZScobn05EwNmO-gOyxWKtSR4",
      "x": "DBB7H7LA-uDH1eCaP__qX2Tq872g4JUUYloYmQDXvIE",
      "y": "a3i1EpZfNSOc9PB2d1lzEAqdXD8KFO-SLwoQYJT0A0I",
      "iat": 1767225600,
      "exp": 1782864000
    },
    {
      "kty": "EC",
      "crv": "P-256",
      "kid": "2tpmr067vXvPxPu_Fl8bKHnoVfq0by3hqTBYX4uaiEA",
      "x": "s5l0IXnsri8H2ER9Uqi38cLuFZyQSS95SFmj_BZbhfU",
      "y": "f8EvA54yH5MBWkZFPbNj4M45cMB1bQn_M0o54YZOCo8",
      "iat": 1782864000,
      "exp": 1798761600,
      "revoked": {
        "revoked_at": 1796428800,
        "reason": "compromised"
      }
    },
    {
      "kty": "EC",
      "crv": "P-256",
      "kid": "H7sF911vJwBuDWjMOOCvrpLHGjSXRULCQGx_vyZiZQ8",
      "x": "WWuo7ATGwBzzIklwZroWF5XeFt9H7t6rvDyK8zifjCg",
      "y": "uwWCkT3p7mEuYLR2kocJzHrLtIRZZfMQZOwxuQU1nBE",
      "iat": 1796428800,
      "exp": 1811808000
    }
  ]
}
```

A credential signed with the first key and an `iat` in the first half of 2026 verifies. Any credential signed with the second key is rejected, whatever its `iat`.

## 4 Verifying a signature

To verify a signature by the subject over an object with Claimed Signing Time *T*, a verifier:

1. Establishes a valid trust chain for the responder, and, if `subordinate_status` is `active`, for the subject, with the responder as the issuer of the Subordinate Statement in it.
2. Obtains a Key History for the subject and the Entity Type from the responder, verifies its signature with the responder's Federation Entity Key, checks `typ`, `iss`, `sub` and `entity_type`, and checks that its `exp` hasn't passed.
3. Finds the key whose `kid` equals the `kid` of the signature, checks that the `kid` is the key's thumbprint, and verifies the signature with it.
4. Checks that *T* is not in the future, allowing for clock skew, and that the key's `iat` ≤ *T* < the key's `exp`.
5. Rejects the signature if the key is revoked with `reason` `compromised`, whatever `revoked_at` and *T* are.
6. Rejects the signature if the key is revoked with another reason, or without a reason, and *T* is at or after `revoked_at`.

Step 5 departs from `revoked_at` on purpose: whoever holds a compromised key also chooses *T*, so no signature by a compromised key can be told apart from a forgery. A trust framework MAY define other reasons with the same effect as `compromised`.

## 5 Former subordinates

A Key History is useful after its subject has left the federation: the objects it signed may still be valid.

- When a subject stops being its Immediate Subordinate, a responder SHOULD go on serving its Key History, with `subordinate_status` `former`. It SHOULD first revoke the keys that are still in their Signing Period, with `reason` `superseded` and a `revoked_at` at the time of leaving, unless it revokes them as `compromised`.
- An Intermediate that stops serving the Key History of a subject, for example because it leaves the federation itself, SHOULD hand it over to its Immediate Superior, which then serves it as a Former Subordinate's.
- A verifier that can't build a trust chain for the subject queries the subject's last known superior or, failing that, the Trust Anchor, and requires `subordinate_status` `former`. A trust framework defines whether such signatures are accepted.

## 6 Relation to other specifications

- **[OpenID Federation], section 8.7, Federation Historical Keys.** Same key members and revocation reasons, for a different set of keys (Protocol Keys of a subordinate, instead of an entity's own Federation Entity Keys), signed by a different party (the superior), and with a different meaning of a key's `exp` (end of the Signing Period).
- **[Subordinate Events].** Records that a subordinate's Federation Entity Keys changed, without the keys. A responder MAY also publish an event when it revokes a Protocol Key; a trust framework would define the event type, such as `protocol_key_revocation`.
- **[Extended Subordinate Listing].** Lists the current state of all subordinates in an unsigned response. It isn't suited to history, because a listing has no record of what was removed and an unaware server ignores unknown parameters. A verifier MAY use it to find which subordinates have changed since a given time (`updated_after`) and then fetch their Key Histories.

## 7 Security considerations

The security considerations of [OpenID Federation] apply. In addition:

- **Backdated signatures.** The check in step 4 of [section 4](#4-verifying-a-signature) relies on a Claimed Signing Time. Anyone who obtains a private key can sign objects with a *T* inside its Signing Period. The check therefore prevents mistakes, not forgeries. What prevents forgery is that the subject destroys a private key at the end of its Signing Period, so that retired keys can't be stolen later, and revocation as `compromised` once a theft is known. A theft that is never detected goes on producing acceptable signatures for as long as the key is listed. Where that risk is unacceptable, a trusted timestamp over the signature, or short-lived signed objects, is needed instead.
- **Destroying keys.** Subjects SHOULD generate Protocol Keys as non-exportable keys in a hardware security module. A trust framework SHOULD require subjects to confirm the destruction of keys at the end of their Signing Period, and to report a key as compromised if they can't.
- **Revocation propagation.** A verifier learns of a revocation only when it fetches a new Key History. The `exp` of the response bounds that delay. Verifiers MUST NOT use a response after its `exp`.
- **Retroactive invalidation.** Revocation as `compromised` invalidates objects that were accepted before. Verifiers that may need to justify a past decision SHOULD keep the signed Key History they relied on.
- **Superior compromise.** The Key History is only as trustworthy as the responder's Federation Entity Keys. A compromise of those is handled as in [OpenID Federation].
- **Thumbprints.** Requiring the `kid` to be the key's thumbprint prevents a `kid` from being reused for another key over the long life of a Key History.

## 8 Privacy considerations

A request names the subject whose signature the verifier is checking, so the responder can see which issuers' objects are verified, and how often. Verifiers MAY cache Key Histories until their `exp`, or fetch those of subjects they deal with regularly in advance, to make individual verifications harder to observe.

## 9 IANA considerations

- **Entity metadata, in the registries where [OpenID Federation] registers its endpoints:** `federation_subordinate_historical_keys_endpoint` and `federation_subordinate_historical_keys_endpoint_auth_methods`, in the `federation_entity` Entity Type.
- **Media type:** `application/subordinate-historical-keys+jwt`.
- **JWT `typ`:** `subordinate-historical-keys+jwt`.
- **JWT claims:** `entity_type` and `subordinate_status`, if not already registered.

## 10 References

| Reference | Description |
| --- | --- |
| [OpenID Federation] | [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) |
| [Subordinate Events] | [OpenID Federation Subordinate Events Endpoint 1.0](https://openid.net/specs/openid-federation-subordinate-events-1_0-ID1.html) |
| [Extended Subordinate Listing] | [OpenID Federation Extended Subordinate Listing 1.0](https://openid.net/specs/openid-federation-extended-listing-1_0-ID1.html) |
| [RFC 2119] | [Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119) |
| [RFC 7638] | [JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638) |
| [RFC 8174] | [Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174) |

## Annex A: Open issues

1. **History of other metadata.** This draft keeps only key history. Other metadata in a Subordinate Statement, such as a credential issuer's display name, could also matter for an old signature. A general "Subordinate Statement in effect at time *T*" is harder to make safe, because Subordinate Statements can be replaced before their `exp`.
2. **Keys from `jwks_uri` and `signed_jwks_uri`.** The superior can only record keys it sees. If a subject publishes Protocol Keys through a URI, the superior has to fetch and record them, or the trust framework has to require `jwks` in the Subordinate Statement.
3. **Completeness of handed-over histories.** A superior that takes over a Key History ([section 5](#5-former-subordinates)) re-signs what it received. The draft doesn't define how it verifies that the history is complete.
4. **One key, several Entity Types.** A key used under two Entity Types appears in two Key Histories, which could disagree about its revocation. A verifier should probably treat a key revoked as `compromised` in either as compromised.

[OpenID Federation]: https://openid.net/specs/openid-federation-1_0.html
[Subordinate Events]: https://openid.net/specs/openid-federation-subordinate-events-1_0-ID1.html
[Extended Subordinate Listing]: https://openid.net/specs/openid-federation-extended-listing-1_0-ID1.html
[RFC 2119]: https://www.rfc-editor.org/rfc/rfc2119
[RFC 7638]: https://www.rfc-editor.org/rfc/rfc7638
[RFC 8174]: https://www.rfc-editor.org/rfc/rfc8174
