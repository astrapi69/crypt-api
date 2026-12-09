# Overview

<div style="text-align: center">

[![Java CI with Gradle](https://github.com/astrapi69/crypt-api/actions/workflows/gradle.yml/badge.svg)](https://github.com/astrapi69/crypt-api/actions/workflows/gradle.yml)
[![Coverage Status](https://codecov.io/gh/astrapi69/crypt-api/branch/develop/graph/badge.svg)](https://codecov.io/gh/astrapi69/crypt-api)
[![Mutation Coverage](https://img.shields.io/badge/mutation%20coverage-100%25-brightgreen)](https://pitest.org/)
[![Open Issues](https://img.shields.io/github/issues/astrapi69/crypt-api.svg?style=flat)](https://github.com/astrapi69/crypt-api/issues)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.astrapi69/crypt-api.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.astrapi69/crypt-api)
[![Javadocs](http://www.javadoc.io/badge/io.github.astrapi69/crypt-api.svg)](http://www.javadoc.io/doc/io.github.astrapi69/crypt-api)
[![MIT license](http://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat)](http://opensource.org/licenses/MIT)
[![Donate](https://img.shields.io/badge/donate-❤-ff2244.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MJ7V43GU2H386)
[![Hits Of Code](https://hitsofcode.com/github/astrapi69/crypt-api?branch=develop)](https://hitsofcode.com/github/astrapi69/crypt-api/view?branch=develop)

</div>

The Crypt API library is a comprehensive cryptographic library containing various classes and interfaces for encryption, decryption, blockchain, algorithms, keys, mechanisms, and providers. Below is an overview of its main components.

### Core Classes and Interfaces

- **Encryption and Decryption Interfaces**:
    - `Encryptor`
    - `Decryptor`
    - `Cryptor`

- **Specific Implementations for Different Data Types**:
    - `ByteArrayEncryptor`
    - `StringEncryptor`
    - `FileEncryptor`
    - `ByteArrayDecryptor`
    - `StringDecryptor`
    - `FileDecryptor`

- **Generic Classes for Object Encryption/Decryption**:
    - `GenericObjectEncryptor`
    - `GenericObjectDecryptor`

### Blockchain Related Interfaces

- **Interfaces for Blockchain Components**:
    - `IBlock`
    - `IAddress`
    - `ITransaction`
    - `INode`

### Algorithm Related Classes

- **Algorithm Representations**:
    - `Algorithm`
    - `CompoundAlgorithm`

- **Specific Algorithm Implementations**:
    - `AesAlgorithm`
    - `HashAlgorithm`
    - `MdAlgorithm`

### Key Management

- **Classes for Key Management**:
    - `KeyStringEntry`
    - `KeyFormat`
    - `KeyType`
    - `KeyFileFormat`
    - `KeySize`

- **Specific Algorithms for Key Generation and Management**:
    - `PemType`
    - `KeyPairGeneratorAlgorithm`
    - `SecretKeyFactoryAlgorithm`

### Mechanisms

- **Different Cryptographic Mechanisms**:
    - `Mechanism`
    - `PBEMechanism`
    - `SaslServerMechanism`
    - `GSSAPIMechanism`
    - `SaslClientMechanism`
    - `ExemptionMechanism`

### Providers

- **Security Providers**:
    - `SecurityProvider`

> Please support this project by simply putting a Github <!-- Place this tag where you want the button to render. -->
<a class="github-button" href="https://github.com/astrapi69/crypt-api" data-icon="octicon-star" aria-label="Star astrapi69/~~crypt-api~~ on GitHub">Star ⭐</a>
>
> Share this library with friends on Twitter and everywhere else you can
>
> If you love this project [![donation](https://img.shields.io/badge/donate-❤-ff2244.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MJ7V43GU2H386)

## License

The source code comes under the liberal MIT License.

## gradle dependency

Replace the variable ${latestVersion} with the current latest version: [![Maven Central](https://img.shields.io/maven-central/v/io.github.astrapi69/crypt-api.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/io.github.astrapi69/crypt-api)

You can first define the version in the ext section and add than the following gradle dependency
to your project `build.gradle` if you want to import the core functionality of crypt-api:

define version in file gradle.properties

```
cryptApiVersion=${latestVersion}
```

or in build.gradle ext area

```
    cryptApiVersion = "${latestVersion}"
```

then add the dependency to the dependencies area

```
    implementation("io.github.astrapi69:crypt-api:$cryptApiVersion")
```

# with new libs.versions.toml file

If you use the new libs.versions.toml file for new automatic catalog versions update

```
[versions]
crypt-api-version=${latestVersion}

[libraries]
crypt-api = { module = "io.github.astrapi69:crypt-api", version.ref = "crypt-api-version" }
```
then add the dependency to the dependencies area

```
    implementation libs.crypt.api
```

## Maven dependency

Maven dependency is now on sonatype.
Check out the [Maven Central page](https://central.sonatype.com/artifact/io.github.astrapi69/crypt-api) for the latest releases.

Add the following maven dependency to your project `pom.xml` if you want to import the core functionality of crypt-api:

Than you can add the dependency to your dependencies:

    <properties>
            ...
        <!-- CRYPT-API version -->
        <crypt-api.version>${latestVersion}</crypt-api.version>
            ...
    </properties>
            ...
        <dependencies>
            ...
            <!-- CRYPT-API DEPENDENCY -->
            <dependency>
                <groupId>io.github.astrapi69</groupId>
                <artifactId>crypt-api</artifactId>
                <version>${crypt-api.version}</version>
            </dependency>
            ...
        </dependencies>

## Semantic Versioning

The versions of crypt-api are maintained with the Simplified Semantic Versioning guidelines.

Release version numbers will be incremented in the following format:

`<major>.<minor>.<patch>`

For detailed information on versioning for this project you can visit this [wiki page](https://github.com/astrapi69/mvn-parent-projects/wiki/Simplified-Semantic-Versioning).

## Verifying the release signatures

The releases on Maven Central are signed with the OpenPGP key

```text
5B2F A6B1 1E29 8BC0 9287  F423 D8C4 0351 8C49 CA75
```

Releases after 10.3 are signed by its signing subkey

```text
6D67 F844 2A6F CC96 BD7C  1B5E 9FCF 7C97 10E2 BD8D
```

valid until 2028-10-09; 10.3 and earlier were signed by the primary key itself. The key, with the subkey, is on keyserver.ubuntu.com and keys.openpgp.org.

To check a download, fetch the key once, then verify the signature that lies next to each file on
Maven Central:

```sh
gpg --keyserver hkps://keys.openpgp.org --recv-keys 5B2FA6B11E298BC09287F423D8C403518C49CA75
gpg --verify crypt-api-10.3.jar.asc crypt-api-10.3.jar
```

gpg answers `Good signature` and prints the `Primary key fingerprint`, for a release signed by the
subkey also the `Subkey fingerprint`. Both have to be the ones above. The warning that the key "is
not certified with a trusted signature" only says that you have not marked the key as trusted in your
own keyring; the fingerprints are what to compare.

## Releasing

What a release consists of, in the order it is run (astrapi69/crypt-api#57):

1. **One pull request** from a `release/X.Y` branch into `develop` with the CHANGELOG entry and
   `projectVersion` without `-SNAPSHOT`
   (`docs: changelog for X.Y, and the version that carries it`), the full build green on it. While
   it is open, the `release-freeze` check holds every other pull request into `develop`. A patch
   release is cut on a `hotfix/X.Y.Z` branch from the release it patches: its fixes and its
   `release/X.Y.Z` pull request go into that branch, which the freeze does not cover, and the
   branch is merged into `develop` once the release is tagged. For the fix of a security advisory
   that is not published yet, the entry carries one neutral SECURITY line and nothing else: no
   advisory id and no description of the defect or of its fix, for example "Fixes a security
   issue; its advisory follows once this release is on Maven Central." The id and the description
   appear first in the advisory itself (step 4).
2. **Tag the merge commit** with `./gradlew tagRelease`, which names it `RELEASE-X.Y`, and push the
   tag. The publish workflow uploads to the Central Portal, where the maintainer releases it. A
   pushed tag is never moved or deleted; a failed run is fixed on the branch and re-run.
3. **Verify on Central**, with the artifacts downloaded inside the command that checks them: the
   jar, pom, `.module`, `-sources.jar`, `-javadoc.jar`, and `gpg --verify` on the `.asc`, as in
   "Verifying the release signatures" above.
4. **GitHub release** from the CHANGELOG entry, created as a draft and published only once every
   run of the tagged commit is green. Where the release carries a security fix, its advisory is
   published first, as soon as the artifacts are verified on Central. Only then does the text of
   the GitHub release name the advisory's id and the draft get published, and a pull request of
   its own against `develop` adds that id to the neutral line of the CHANGELOG and changes nothing
   else: the description stays in the advisory.
5. **`master` follows the release**: a fast-forward where `master` is an ancestor of the tag
   (`git push origin "RELEASE-X.Y^{commit}:master"`), otherwise a merge of the tag on `master`
   (`git merge --no-ff "RELEASE-X.Y^{commit}"`), never a force push. Afterwards
   `git diff RELEASE-X.Y master` is empty - `master` is always the latest release, nothing else.
6. **Open the next cycle**: `projectVersion` to the next `-SNAPSHOT`, and `apiBaselineVersion` to the
   release just made, so the compatibility gate compares against what is actually out.
7. **Bump drafts in the consumers**: in every repository of the family that declares crypt-api, a
   draft pull request that raises it to the release and shows the build before and after it, so
   that a break shows the day the release appears. A patch or minor release is taken over like any
   other dependency update; a new major gets a change of its own, with migration notes.

`./gradlew build` runs `apiCompatibility` as part of `check`: it compares the public API with
release `apiBaselineVersion` from Maven Central and, within the same major version, fails on a
binary or source incompatible change unless a documented entry (element, reason, issue) in
`gradle/api-compatibility-exclusions.gradle` accepts it; a higher major only reports it.

**A security fix on its way to a release.** Until its advisory is published, nothing public says
that a change is the fix of an advisory, or describes the defect: not the branch name, not the
commit message, not the title or the body of the pull request, not the name or the messages of a
test, not a test plan and not the CHANGELOG beyond the neutral line of step 1 (rules AG-032 and
AG-117 of the
[rules this family is developed by](https://github.com/astrapi69/astrapi69/blob/main/rules/core/security.md)).
This holds whoever found the defect, the maintainer included ([SECURITY.md](SECURITY.md)). A fix
made in an advisory's private fork reaches a public branch as one squash commit with a neutral
message, because the commits of a pull request stay readable after it is merged. It reaches only
the branch of its release (`release/X.Y`, or `hotfix/X.Y.Z` for a patch release), shortly before
the tag, and not `develop` ahead of the release: its code shows the defect to anyone who reads the
diff. mystic-crypt, which releases the same way, is why this is written down: the pull request of
its 13.11.1 fix and its CHANGELOG entry described the fix about two hours before the advisory was
published (astrapi69/mystic-crypt#337).

## Want to Help and improve it? ###

The source code for crypt-api are on GitHub. Please feel free to fork and send pull requests!

Create your own fork of [astrapi69/crypt-api/fork](https://github.com/astrapi69/crypt-api/fork)

To share your changes, [submit a pull request](https://github.com/astrapi69/crypt-api/pull/new/develop).

Don't forget to add new unit tests on your changes. This library is at 100% line and branch
coverage with a 100% PIT mutation score (every one of the 78 generated mutants is killed by a
test) - please keep it there. The testing strategy shared across `crypt-api`, `crypt-data` and
`mystic-crypt` is documented in
[mystic-crypt/docs/TESTING.md](https://github.com/astrapi69/mystic-crypt/blob/develop/docs/TESTING.md):
parameterized tests with records per case, property plus negative assertions, and an independent
verification loop behind the numbers.

`./gradlew build` runs `apiCompatibility`, which compares the public API with the last release on
Maven Central and, within the same major version, fails on a binary or source incompatible change
unless a documented entry (element, reason, issue) in `gradle/api-compatibility-exclusions.gradle`
accepts it; a higher major only reports it.

## Contacting the Developers

Do not hesitate to contact the crypt-api developers with your questions, concerns, comments, bug reports, or feature requests.
- Feature requests, questions and bug reports can be reported at the [issues page](https://github.com/astrapi69/crypt-api/issues).

## Note

No animals were harmed in the making of this library.

## Support this project

If crypt-api is useful to you, a star on [GitHub](https://github.com/astrapi69/crypt-api) helps others find it.
Sharing it or reporting a bug helps just as much.

If you would like to contribute financially, the channels are on the repository's Sponsor button, which
reads [.github/FUNDING.yml](.github/FUNDING.yml): GitHub Sponsors, Liberapay, Ko-fi and PayPal.

## Credits

|**Sonatype Central repository**|
|     :---:      |
|[![Maven Central](https://img.shields.io/maven-central/v/io.github.astrapi69/crypt-api.svg?style=for-the-badge)](https://central.sonatype.com/artifact/io.github.astrapi69/crypt-api)|
|Special thanks to [sonatype repository](https://www.sonatype.com) for providing a free maven repository service for open source projects|
|     <img width=1000/>     |

|**javadoc.io**|
|     :---:      |
|[![Javadocs](http://www.javadoc.io/badge/io.github.astrapi69/crypt-api.svg)](http://www.javadoc.io/doc/io.github.astrapi69/crypt-api)|
|Special thanks to [javadoc.io](http://www.javadoc.io) for providing a free javadoc documentation for open source projects|
|     <img width=1000/>     |

## Git hooks

The repository's git hook lives in `.githooks`: `pre-commit`, which refuses a commit whose files Spotless would
format. Activate them once per clone or worktree:

```bash
git config core.hooksPath .githooks
```
