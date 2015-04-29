### Gradle
This library now works with gradle and will soon be available on the central maven repository. For the moment its on jCenter at [Bintray](https://bintray.com/mrwonderman/maven/squareprogressbar/view). Just add the following repository to your root build.gradle:

    allprojects {
        repositories {
            jcenter()
            maven { url "https://dl.bintray.com/mrwonderman/maven" }
        }
    }

Then in your app build.gradle:

    dependencies {
        // other repos ...
        compile(group: 'ch.halcyon', name:'squareprogressbar', version:'1.5.0')
    }

### Where can I find some example code? / How do I use this?
You can find the general usage with all the possibilities here: [Usage](https://github.com/mrwonderman/android-square-progressbar/wiki/Usage)

If you want some examples that you can copy&paste then check this page: [Examples](https://github.com/mrwonderman/android-square-progressbar/wiki/Examples)
### How do I contribute? / I found a bug!
See the following page for more information [How To Contribute](https://github.com/mrwonderman/android-square-progressbar/wiki/How-To-Contribute).