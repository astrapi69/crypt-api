## Change log
----------------------

Version 10.4-SNAPSHOT
-------------

CHANGED:

- build only: Gradle 9.9.4, test-results-complete 1.1 and version-catalog-update 1.1.3; the API comparison runs on
  japicmp 1.1.0
- build only: a javadoc error or warning stops the build, so that none reaches the published -javadoc.jar. The two broken
  links and the type parameter without a description that were there are corrected
- the javadoc jar holds no web fonts any more, which made it about 4 MB larger; the pages use the fonts of the system

Version 10.3
-------------

ADDED:

- SecretKeyFactoryAlgorithm.PBKDF2_WITH_HMAC_SHA256 and PBKDF2_WITH_HMAC_SHA512, with their
  string constants. The javadoc named the PBKDF2 family while the enum had no member of it, so
  every consumer wrote "PBKDF2WithHmacSHA256" or "PBKDF2WithHmacSHA512" as a literal: lethenon for
  the BIP-39 seed, mystic-crypt in Pbkdf2Support and PassphraseCryptor. A test asks the JDK for a
  SecretKeyFactory under each name (#15)

CHANGED:

- build only: an API compatibility gate (apiCompatibility, part of check), as in crypt-data#71.
  japicmp compares the jar with the last release on Maven Central (apiBaselineVersion=10.2);
  within the same major a binary or source incompatibility fails the build. crypt-api is the top
  of the family, so a removed or renamed constant here breaks both libraries below it (#13)
- build only: the publish workflow calls nmcp's real task instead of its deprecated alias, and
  offers a snapshot rehearsal so that path is EXECUTED before a tag depends on it. Rehearsed on
  2026-10-02 (run 37020821954, green): 10.3-20261002.143536-6 reached the Central snapshot
  repository and `gpg --verify` accepted its signature. A release that finds no signing key now
  refuses instead of uploading unsigned (#16, #18)


Version 10.2
-------------

CHANGED:

- build only: the RELEASE-10.1 line is merged back into develop. Everything that release
  introduced had stayed on the tag: the Maven Central publish workflow, the README's link to the
  Portal instead of the dead OSSRH one, and the removal of the license and grgit plugins. develop
  had none of it, which is why this changelog claimed under 10.1 that grgit was gone while
  build.gradle still applied it
- build only: tagRelease no longer comes from grgit. It is a plain 'git tag' Exec task in
  gradle/tagging.gradle, matching mystic-crypt. That file was named in RELEASE-10.1's
  gradle-files.list but never committed, so the tag as published does not build from a clean
  checkout - it worked only in the working copy the release was cut from
- build only: the Gradle 10 deprecation sources are gone, so the build no longer warns about
  behaviour that is scheduled to be removed
- build only: the gradle/ directory is no longer ignored, so the split build configuration is
  version controlled with everything else
- build only: signing falls back to the local gpg command when no key is in the environment, which
  is what a release prepared by hand needs


Version 10.1
-------------

CHANGED:

- build only: the license and grgit plugins are gone and a Maven Central publish workflow takes
  their place, so a pushed RELEASE tag uploads the artifacts

DOCUMENTATION:

- the dead OSSRH link is replaced by the one for the Maven Central Portal

This section was written after the fact. 10.1 was released while the changelog still carried an
empty 10.1-SNAPSHOT heading, so what shipped is reconstructed from the commits between
RELEASE-10.0.0 and RELEASE-10.1.


Version 10.0.0
-------------

CHANGED:

- BREAKING: minimum required JDK raised from 17 to 25 (LTS), matching crypt-data and
  mystic-crypt. Published bytecode now targets JDK 25, so consumers on JDK 17-24 can no longer
  load this artifact - hence the major version bump. CI's setup-java (gradle.yml, codeql.yml)
  updated to match.
- Maven Central publishing switched from AUTOMATIC to USER_MANAGED: CI uploads and validates
  the deployment, release to Central is approved manually in the Central Portal.
- test quality: 100% line and branch coverage, PIT mutation score 100% (78/78 mutants killed,
  test strength 100%). The one previously untested method, SecurityProvider.fromName, now has
  record-driven parameterized tests covering case-insensitive matching, the UNKNOWN fallback and
  null input. The shared testing strategy is documented in mystic-crypt/docs/TESTING.md.

Version 9.7
-------------

ADDED:

- new post-quantum algorithm constants to KeyPairGeneratorAlgorithm: ML_KEM_512/768/1024
  (FIPS 203 key encapsulation), ML_DSA_44/65/87 (FIPS 204 signatures), and the 12 pure
  SLH_DSA_* parameter sets (FIPS 205 hash-based signatures, SHA2/SHAKE x 128/192/256 x S/F),
  verified against Bouncy Castle's actual registered JCA names

CHANGED:

- added PIT mutation testing (opt-in, run via `./gradlew pitest`), not wired into check/build

Version 9.6
-------------

ADDED:

- new constants Ed25519/Ed448 to KeyPairGeneratorAlgorithm, completing the pair with the
  existing X25519/X448 key-agreement constants for the signature side; both are natively
  supported by the JDK since JDK 15, no Bouncy Castle needed

CHANGED:

- expanded Javadoc on CompoundAlgorithm's ITERATIONCOUNT, PASSWORD and SALT constants to
  document them explicitly as legacy-only values unsuitable as defaults for new encryption

Version 9.5
-------------

**Bug Fixes**

- Fixed `KeyStringEntry.BEGIN_PUBLIC_KEY_PREFIX` and `END_PUBLIC_KEY_SUFFIX` resolving to
  private-key PEM markers instead of public-key markers, due to a copy-paste error. The test
  fixture had the wrong value baked in as "expected", masking the bug.

**CI/Build**

- Gated the Maven Central publish step behind a successful build and excluded it from pull
  request runs, so untested code can no longer be published.
- Upgraded Gradle wrapper 8.9 -> 9.7.0.
- Bumped GitHub Actions to current major versions (`checkout@v7`, `setup-java@v5`,
  `setup-gradle@v6`, `codecov-action@v7`) to drop the Node.js 20 deprecation warning.
- Added a CodeQL security-scanning workflow.

**Improvements**

- Enabled the `-Xlint:deprecation` and `-Xlint:unchecked` compiler flags.
- Fixed the JPMS module name in `module-info.java` to match the actual exported package
  (`io.github.astrapi69.crypt.api`, was `io.github.astrapisixtynine.crypt.api`).
- Removed unused test dependencies (`meanbean`, `jsoup`, `file-worker`).
- Fixed stale class references and a dead Maven Central badge in `README.md`.

Version 9.4
-------------

**New Features**

- Added automatic publishing to Maven Central via GitHub Actions workflow.

**Improvements**

- Updated core dependencies to stable versions:
    - JUnit Jupiter & Platform to 6.1.3
    - Spotless Plugin to 8.10.0
    - File Worker to 19.0
    - Silly Collection to 28.1
    - JSoup to 1.23.1
    - Grgit to 5.3.3
    - Version Catalog Update Plugin to 1.1.1
- Improved credential handling in `publishing.gradle` to support local builds without mandatory properties (fallback to
  empty strings).
- Signing now uses in-memory PGP keys (`GPG_PRIVATE_KEY`/`GPG_PASSPHRASE`) so release signing works on CI runners
  without a local GPG keyring.

**Configuration Changes**

- Migrated Sonatype configuration to the Central Portal (legacy `oss.sonatype.org`/`s01.oss.sonatype.org` were
  sunset 2025-06-30). Release deploys now go through the OSSRH Staging API compatibility endpoint
  (`ossrh-staging-api.central.sonatype.com`), snapshots through the native Central Portal snapshot repository
  (`central.sonatype.com/repository/maven-snapshots`).
- Removed the unused `io.github.gradle-nexus.publish-plugin` (dead code, never wired to the `publish` task, and
  pointed at an already-defunct host).
- Updated project version to `9.4`.
- Removed unused flags from version catalog update configuration.

**Notes**

- Requires a Central Portal user token (generated at central.sonatype.com, not the old Sonatype JIRA login) stored
  as GitHub Secrets `OSSRHUSERNAME`/`OSSRHPASSWORD`, plus `GPG_PRIVATE_KEY`/`GPG_PASSPHRASE`, for the CI/CD pipeline
  to succeed.

Version 9.3
-------------

ADDED:

- new test dependency file-worker
- new test dependency jsoup
- new enum class SECGCurveAlgorithm with all elliptic curve algorithms from the Standards for Efficient Cryptography
  Group (SECG)
- new enum class SSLContextAlgorithm that represents the different SSL/TLS algorithms that can be used with SSLContext
- new enum class JCEAlgorithm that represents various algorithms provided by the Java Cryptography Extension (JCE)
- new enum value SUN_X509 in enum class KeyManagerFactoryAlgorithm that represents the algorithm 'SunX509'

CHANGED:

- overview section in README.md file extended with explanation of all packages
- extracted the 'import gradle files'-section to its own gradle file apply-gradle-files.gradle

Version 9.2
-------------

CHANGED:

- rename of module from crypt.api to io.github.astrapisixtynine.crypt.api
- remove of deprecated enum class CompoundAlgorithm

Version 9.1
-------------

ADDED:

- new enum class BrainpoolCurveAlgorithm with all elliptic curve algorithms from Brainpool
- new libs.versions.toml file for new automatic catalog versions update

CHANGED:

- update gradle to new version 8.9
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 7.0.0.BETA1
- update of test dependency junit-jupiter-api to the new version 5.11.0-M2

Version 9
-------------

ADDED:

- new constant PASSWORD in enum class CompoundAlgorithm for a default password
- new test-dependency 'com.github.meanbeanlib:meanbean' for unit testing in version 3.0.0-M9

CHANGED:

- update of jdk to version 17
- update gradle to new version 8.7
- update of gradle plugin dependency 'com.github.ben-manes.versions.gradle.plugin' to the new minor version 0.51.0
- update of gradle-plugin dependency 'org.ajoberstar.grgit:grgit-gradle' in version 5.2.2
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.25.0
- update of test dependency junit-jupiter-api to the new version 5.10.2
- removed all deprecated enum values

Version 8.7
-------------

ADDED:

- new enum field value 'UNKNOWN' to all enum classes for default return value if the enum value is resolved over a
  string value

CHANGED:

- update gradle to new version 8.3
- update of gradle plugin dependency 'com.github.ben-manes.versions.gradle.plugin' to the new minor version 0.48.0
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.21.0
- update of test dependency junit-jupiter-api to the new version 5.10.0

Version 8.6
-------------

ADDED:

- new enum class SecureRandomAlgorithm for SecureRandom algorithms
- new enum class PolicyType for Policy type
- new enum class MessageDigestAlgorithm for MessageDigest algorithms
- new enum class KeyFactoryAlgorithm for KeyFactory algorithms
- new enum class KeyGeneratorAlgorithm for KeyGenerator algorithms
- new enum class KeyManagerFactoryAlgorithm for KeyManagerFactory algorithms
- new enum class CipherAlgorithm for Cipher algorithms
- new enum class ExemptionMechanism for Exemption mechanisms
- new enum class GSSAPIMechanism for GSSAPI mechanisms
- new enum class KeyAgreementAlgorithm for KeyAgreement algorithms
- new algorithms to the enum class KeyPairGeneratorAlgorithm that have come with jdk 11
- new algorithms to the enum class MacAlgorithm that have come with jdk 11
- new modes to the enum class Mode that have come with jdk 11

CHANGED:

- update gradle to new version 8.2.1
- update of test dependency junit-jupiter-api to new version 5.10.0-RC1
- moved all algorithm enum classes related with keys to its own package 'io.github.astrapi69.crypt.api.algorithm.key'

Version 8.5
-------------

ADDED:

- new enum class SecretKeyAlgorithm for secret key algorithms

CHANGED:

- update gradle to new version 8.2
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.19.0
- update of test dependency junit-jupiter-api to new version 5.10.0-M1
- update of test dependency silly-collection to new version to 21

Version 8.4
-------------

CHANGED:

- update of gradle plugin dependency com.github.ben-manes.versions.gradle.plugin to new minor version 0.43.0
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.11.0
- update of test dependency junit-jupiter-api to new version 5.9.1
- update of test dependency silly-collection to new version to 20.1
- removed unsupported algorithm MD4 from the enum ChecksumAlgorithm

Version 8.3
-------------

CHANGED:

- rename of main package 'io.github.astrapi69.crypto. *' to new 'io.github.astrapi69.crypt.api.*'
- update of module-info.java file to the new package

Version 8.2
-------------

ADDED:

- new enum class ChecksumAlgorithm for possible checksum algorithms

CHANGED:

- update gradle to new version 7.5.1
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.9.0
- update of test dependency junit-jupiter-api to new version 5.9.0

Version 8.1
-------------

ADDED:

- new enum class KeyStringEntry that holds prefixes for PEM value entries

CHANGED:

- export all packages in module-info.java file
- rename of all packages that was in plural form to singular form

Version 8
-------------

ADDED:

- new module-info.java file

CHANGED:

- update of jdk to version 11
- update gradle to new version 7.5
- update of gradle-plugin dependency 'org.ajoberstar.grgit:grgit-gradle' in version 5.0.0
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' in version 6.8.0
- update of test dependency junit-jupiter-api to new version 5.9.0-RC1
- update of test dependency silly-collections to new version to 18.2
- removed deprecated DSA field in enum KeystoreType

Version 7.7
-------------

ADDED:

- improve gradle build performance by adding new gradle parameters for caching, parallel, configure on demand and file
  watch
- new test dependency junit-jupiter-api in new minor version 5.8.2
- new enum PemType

CHANGED:

- update gradle to new version 7.3.3
- update of gradle plugin dependency com.github.ben-manes.versions.gradle.plugin to new minor version 0.42.0
- update of test dependency silly-collections to new major version 18
- removed test dependency testng
- removed test dependency meanbean

Version 7.6.1
-------------

CHANGED:

- update gradle to new version 7.2

Version 7.6
-------------

ADDED:

- new enum classes for algorithms
- new enum classes for types
- new enum classes for encoding
- new KeyFactory algorithm 'RSASSA-PSS' added to the enum KeyPairGeneratorAlgorithm
- new unit tests created for verify the values of the enums
- new field UNKNOWN in enum class KeyFileFormat for unknown file formats

CHANGED:

- update gradle to new version 7.1
- changed all test dependencies from groupid de.alpharogroup to new groupid io.github.astrapi69
- update gradle-plugin dependency of gradle.plugin.com.hierynomus.gradle.plugins:license-gradle-plugin to new version
  0.16.1
- update of test dependency silly-collections to new version to 8.7

Version 7.5
-------------

ADDED:

- new interface Passwordable that can be implemented from classes that want to encrypt or decrypt with a password
- new algorithm 'AES/CBC/PKCS5Padding' in the enum KeyPairWithModeAndPaddingAlgorithm

CHANGED:

- downgrade gradle to version 6.9
- update of com.github.ben-manes.versions.gradle.plugin to new version 0.39.0

Version 7.4
-------------

ADDED:

- new compound algorithm 'SHA1withRSA', 'SHA256withRSA', 'SHA384withRSA' and 'SHA512withRSA', to enum CompoundAlgorithm
- new hash algorithm 'SHA224' to enum HashAlgorithm
- new field data in interface IBlock created

CHANGED:

- changed to new package io.github.astrapi69
- update gradle to new version 7.0.2
- extracted project properties to gradle.properties

Version 7.3
-------------

ADDED:

- new build system gradle

CHANGED:

- removed maven build system and all related files
- removed all lombok dependent imports

Version 7.2
-------------

ADDED:

- new value NONE to Operation enum

CHANGED

- removed value TITLE_CASE from Operation enum

Version 7.1
-------------

ADDED:

- new interface for encrypt an generic java object to a File object
- new interface for decrypt an encrypted {@link File} object that was previously encrypted and return the decrypted
  result as generic object

Version 7
-------------

ADDED:

- this changelog file
- moved crypt-api to this project
