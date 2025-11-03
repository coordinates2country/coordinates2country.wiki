Good news: developers do not need to read this. These instructions are mainly intended for the maintainer (currently Nicolas Raoul) and for contributors. For instructions on how to use this library in your software, see the project's homepage.

# How to build the library

1. In case you modified `countries.xcf`, generate the gray map as described in the section below.
2. Run `./gradlew build` or `./build.sh`. If it finishes successfully, it means that the unit tests are passing.

# How to generate the gray map

- Open `countries.xcf` in Gimp
- Image > Duplicate
- Colors > Components > Extract component
- Select component `RGB Red`
- File > Export As
- Filename: data/countries-8bitgray.png
- Click the `Export` button
- Select `8bpc GRAY`, disable all checkboxes, set the compression level to the highest possible (9)
- Click the `Export` button

When modifying the map, you can modify colors to see better, as long as you keep the RGB red component.

# Release procedure

1. If you do not yet have a GPG key or lost it, create one:

```
$ brew install gnupg2
$ gpg --gen-key
$ gpg --list-keys
$ gpg --export-secret-keys > ~/.gnupg/secring.gpg
$ gpg --keyserver hkp://keyserver.ubuntu.com --send-keys <... the last 8 digits of the key displayed by gpg --list-keys ...>
```

Wait until reflected by `gpg --keyserver hkp://keyserver.ubuntu.com --search-keys <your email>`.

2. If not done yet, in the project's directory create a `gradle.properties` file containing:

```
signing.keyId=<... the last 8 digits of the key displayed by gpg --list-keys ...>
signing.password=<... the GPG password you chose ...>
signing.secretKeyRingFile=/Users/nicolasraoul/.gnupg/secring.gpg
centralUsername=... (actually the name of a token generated at https://central.sonatype.com/usertoken) ...
centralPassword=... (password of that token) ...
```

3. Build per the instructions above.
4. Increase version number in `build.gradle`, `run.sh`, `README.md`.
5. Run the commands below, with the correct version string (_OSSRH was deprecated but no official Gradle plugin is ready yet according to https://central.sonatype.org/publish/publish-portal-gradle/ so the release procedure is very tedious currently_):

```
./gradlew clean build publishToMavenLocal -Pchecksum=true

cd ~/.m2/repository/io/github/coordinates2country/coordinates2country/1.10

for file in *.jar *.pom *.module; do \
  [ -f "$file" ] && md5sum "$file" | awk '{print $1}' > "$file.md5" && \
  sha1sum "$file" | awk '{print $1}' > "$file.sha1"; \
done

cd ~/.m2/repository
zip -r ~/coordinates2country.zip io/github/coordinates2country/coordinates2country/1.10/
```

6. At https://central.sonatype.com/publishing there will be a new item, which will get validated in a few seconds. Once validated click `Publish`. Within 10 minutes it should become `Published`.
7. Similarly modify and release the Android version.
8. Update the library version number in the two sample projects.

# Info

Source image: https://commons.wikimedia.org/wiki/File:Internationalwaters.png Kvasir Creative Commons Attribution-Share Alike 3.0 Unported, 2.5 Generic, 2.0 Generic and 1.0 Generic license.

Projection: https://en.wikipedia.org/wiki/Equirectangular_projection with phi0=0 and lambda0=0

Useful maps: https://farm8.staticflickr.com/7292/10134658063_fca4fc3da2_o.jpg https://i.imgur.com/lzm0fWN.png