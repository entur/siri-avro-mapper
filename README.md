# siri-avro-mapper

Avro datamodel and mapping-utilities to convert SIRI-data between JAXB <-> Avro

JAXB-datamodel can be found at https://github.com/entur/siri-java-model

## Releasing

Pushes to `master` only build. To publish a release to Maven Central, open
[Actions > Release to Maven Central](https://github.com/entur/siri-avro-mapper/actions/workflows/release.yml),
click **Run workflow** and choose the increment:

| From `1.2.3-SNAPSHOT` | Releases | Next version |
|---|---|---|
| `patch` (default) | 1.2.3 | 1.2.4-SNAPSHOT |
| `minor` | 1.3.0 | 1.3.1-SNAPSHOT |
| `major` | 2.0.0 | 2.0.1-SNAPSHOT |

The workflow commits both versions to `master` and tags the release. Do not change the version in `pom.xml` by hand.
