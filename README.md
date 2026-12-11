# Todd Upshaw - Photo Gallery

Android Studio Java project for the ECPI Personal Photo Gallery performance assessment.

## Features
- Splash screen showing "Todd Upshaw" and "My Photo Gallery"
- Main gallery with six thumbnail images in a two-column grid
- Tap any thumbnail to open a larger image on a detail screen
- Custom gallery launcher/action-bar-style icon
- Clear comments identifying Todd Upshaw in each Java source file

## Open and run
1. Extract this ZIP file.
2. In Android Studio, choose **Open** and select the `Todd_Upshaw_PhotoGallery` folder.
3. Allow Gradle sync to finish. Use JDK 17 with Android Gradle Plugin 8.7.3.
4. Create or select an Android emulator (API 23 or newer), then press **Run**.
5. Confirm the splash screen, six-image gallery, and image detail screen.

## Replace the sample artwork with personal photos
The six included drawable XML files are original sample illustrations so the project runs without downloading assets. To use personal photos, copy six JPG/PNG files into `app/src/main/res/drawable/` using lowercase names and update the `photoImages` array in `MainActivity.java` to reference them (for example, `R.drawable.family_photo`).

## Submission evidence
Capture real screenshots from the running emulator with the Windows taskbar/system date and time visible:
- Splash screen with Todd Upshaw and My Photo Gallery
- Main gallery showing all six thumbnails and title/icon
- Enlarged image after selecting a thumbnail
- Java source code showing the Todd Upshaw comment and gallery click behavior

Do not submit placeholder or fabricated emulator screenshots.
