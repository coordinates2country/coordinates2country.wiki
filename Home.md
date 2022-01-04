# Release procedure

1. Increase version number in `build.gradle`
2. Run `./gradlew publish`
3. At https://s01.oss.sonatype.org/#stagingRepositories click `Close`, `Refresh`, wait a few minutes, `Release`.