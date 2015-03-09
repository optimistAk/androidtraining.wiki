These instructions are for a fresh install of your Android dev environment on a Mac OS X (10.9+)

1. Download the Android Studio (preferably along with SDK or you can install SDK separately and link it as well) http://developer.android.com/sdk/index.html You may need to explicitly specify the SDK folder if prompted for.
2. From the SDK manager, pick and choose all the stuff you need. (Install the SDK platform, Intel images, Googple API and the Google APIs for the Intel system images)
3. From the extras, make sure you install "Intelx86 Emulator Accelerator HAXM) installed. Otherwise, your emulator won't start and throw an error saying. (you will face this http://stackoverflow.com/questions/28619123/hax-is-working-and-emulator-runs-in-fast-virt-mode)
4. Install everything with the Android 5.0.1 (API 21 lollipop) to be consistent across the board. Don't worry about the previous ones, the gradle build will fetch and install them on the fly in case your app needs an old one.
5. You will need JDK7 as a prerequisite for this to run. If the SDK install doesn't do this already and you get a message asking for JDK7, download and install Java JDK7 (http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html --- jdk-7u76-macosx-x64.dmg)
6. You may need to explicitly link the JDK7 folder path, run "/usr/libexec/java_home -v 1.7" to get the exact path and enter that in the prompted field on the settings UI. I have this value "/Library/Java/JavaVirtualMachines/jdk1.7.0_75.jdk/Contents/Home"

You should be all set, run your app and have fun developing :)