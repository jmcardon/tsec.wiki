Below is our general roadmap:

## Last updated Nov 19, 2017:

## Upcoming Feature Overview (this may change with slightly smaller releases to accommodate milestones  in http4s, cats and related projects which tsec depends on)
- [ ] Improving tsec-http4s api.
- [ ] TSec-libsodium
- [ ] Asymmetric Ciphers

## Upcoming Feature overview for 0.0.1-M6:
- [`cats.evidence.Is` instances available publicly in companion object](https://github.com/jmcardon/tsec/issues/47)
- [Fix arbitrary effect in JWTMacM](https://github.com/jmcardon/tsec/issues/47)
- (Tentative) `tsec-libsodium`. If not, in next milestone.

Revised:
- ~~- [ ] OAuth2-based authentication~~ This will be part of http4s (will PR myself)
- ~~Rate limiting~~ [Fabio's upperbound](https://github.com/SystemFw/upperbound) will focus on this.

## Upcoming Feature overview for 0.0.1-M5:
- [X] Authenticator moved to AuthenticatorService
- [X] General Authenticator interface
- [X] expiration duration changed to expiry.
- [X] CSRF BugFixes
- [X] JWTMac Fix Base64URL to conform to RFC7515
- [X] Compose authenticator endpoints.

## Upcoming Feature overview for 0.0.1-M4:
- [X] Credentials-based authentication
- [X] CSRF
- [X] Improved Documentation
- [X] Bearer Token Authenticator
- [X] SecureRandomId generation

~~File hashing helpers~~ Covered by fs2 already.

## Feature overview for 0.0.1-M3:
- [X] Updated version to Cats RC1, circe 0.9.0-M2 and Http4s 0.18-M5.

## Feature overview for 0.0.1-M2:
- [X] Http4s Authentication, Authorization and tests. This includes JWT(stateless and with backing store), signed cookie, encrypted cookie (Stateless and with backing store)

## Feature overview for 0.0.1-M1:
General:
- [x] Sensible defaults.

JCA:
- [x] MessageDigests
- [x] MessageDigests Testing
- [x] Symmetric ciphers (Missing PBE, blowfish and ARCFOUR)
- [x] Symmetric Cipher tests
- [x] KeyGenerators for ciphers and macs
- [x] KeyGenerator for mac
- [x] KeySpec
- [x] Mac
- [x] Mac tests
- [x] Signatures (Relies on bouncy castle)
- [x] Signature Tests

Password Hashing:
- [x] BCrypt (jBCrypt)
- [x] SCrypt (wg/scrypt)
- [x] Password hasher tests

Server-side app goodies
- [x] JWS/JWT implementation (WIP)
- [x] JWT testing(Mac)
- [x] JWT testing(Signatures)

## Nice to haves(future, with no immediate plans to tackle):

JCA
- [ ] Asymmetric Ciphers (WIP by robert)
- [ ] Asymmetric Cipher tests
- [ ] AlgorithmParameters nailed down for every possible asymm algorithm, where useful
- [ ] SSL related stuff (backburner, low uses cases). The only people that ever need this are using it for server frameworks.

Sphlib
- [ ] [Integrate sphlib hashing](http://www.saphir2.com/sphlib/)

BouncyCastle:
- [ ] SSL related stuff (backburner, low uses cases)


### Will probably no longer tackle
#### Password hashing:
* PBKDF2 (wg)
* Pure Scala BCrypt
* Pure Scala SCrypt

*Reason*: Don't need to reinvent the wheel, what we have is good enough

## Looking for contributors:
(mostly because the majority of people already contributing to this project don't use these):
Server-side:
- [ ] Akka-http authentication 
- [ ] Play-http authentication (Optional, play already has silhouette)

### Other things on the list:
- Articles and education. There are so many different use cases: File integrity management, Token encryption, passwords (everyone and their mom is still on bcrypt and it's 2017 if anything we improve in our community it's getting rid of this).. so on and so forth. Tutorials on some of this stuff would be nice.
- Implementing some of these in pure scala, particularly the passwordhashers.