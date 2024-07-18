# Release procedure

1. Run `./gradlew build`, or `./build.sh` if you modified anything in the `data` folder. If it finishes successfully, it means that the unit tests are passing.
2. Increase version number in `build.gradle`, `run.sh`, `README.md`.
3. Run `./gradlew publish`
4. At https://s01.oss.sonatype.org/#stagingRepositories click `Close`, `Refresh`, wait a few minutes, `Release`.
5. Increase version number in README.md.
6. Similarly modify and release the Android version.
7. Update the library version number in the two sample projects.

# Generate the gray map

- Open countries.xcf in Gimp
- Image > Duplicate
- Colors > Components > Extract component
- Select component `RGB Red`
- File > Export As
- Filename: data/countries-8bitgray.png
- Click the `Export` button
- Select `8bpc GRAY`, disable all checkboxes, set the compression level to the highest possible (9)
- Click the `Export` button

When modifying the map, you can modify colors to see better, as long as you keep the RGB red component.

# Info

Source image: https://commons.wikimedia.org/wiki/File:Internationalwaters.png Kvasir Creative Commons Attribution-Share Alike 3.0 Unported, 2.5 Generic, 2.0 Generic and 1.0 Generic license.

Projection: https://en.wikipedia.org/wiki/Equirectangular_projection with phi0=0 and lambda0=0

Useful maps: https://farm8.staticflickr.com/7292/10134658063_fca4fc3da2_o.jpg https://i.imgur.com/lzm0fWN.png

Publishing an Android/Kotlin library to maven-central: https://mrcurious.medium.com/publishing-your-android-kotlin-library-to-maven-central-in-2021-df263a4f2cbc