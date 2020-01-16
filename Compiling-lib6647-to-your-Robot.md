## Compiling lib6647 to your Robot
**lib6647** must be added as a dependency in your Robot's _build.gradle_ file, as well as the **jackson** library that it requires.

First, add the following url to your Maven repositories in _build.gradle_: https://jitpack.io. This is to effortlessly compile code from any github project release or commit into your code.

Your _build.gradle_ file should look like this (if no other Maven repositories are present):

```
    repositories {
        mavenCentral()
        maven {
            url 'https://jitpack.io'
        }
    }
```

Then, add **lib6647**, **jackson-core**, **jackson-databind**, and **jackson-annotations** as a dependency in your _build.gradle_'s dependencies like so:

```
    // https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind
    compile group: 'com.fasterxml.jackson.core', name: 'jackson-databind', version: '2.10.1'
    // https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-core
    compile group: 'com.fasterxml.jackson.core', name: 'jackson-core', version: '2.10.1'
    // https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-annotations
    compile group: 'com.fasterxml.jackson.core', name: 'jackson-annotations', version: '2.10.1'

    // lib6647
    compile group: 'com.github.pacoito123', name: 'lib6647', version: '-SNAPSHOT'
```

Your dependencies in should look like this (again, if none other than WPILib's dependencies are present):

``` 
    dependencies {
        // WPILib dependencies.
        implementation wpi.deps.wpilib()
        nativeZip wpi.deps.wpilibJni(wpi.platforms.roborio)
        nativeDesktopZip wpi.deps.wpilibJni(wpi.platforms.desktop)

        implementation wpi.deps.vendor.java()
        nativeZip wpi.deps.vendor.jni(wpi.platforms.roborio)
        nativeDesktopZip wpi.deps.vendor.jni(wpi.platforms.desktop)

        testImplementation 'junit:junit:4.12'

        // https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind
    	compile group: 'com.fasterxml.jackson.core', name: 'jackson-databind', version: '2.10.1'
    	// https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-core
    	compile group: 'com.fasterxml.jackson.core', name: 'jackson-core', version: '2.10.1'
    	// https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-annotations
    	compile group: 'com.fasterxml.jackson.core', name: 'jackson-annotations', version: '2.10.1'

        // lib6647
        compile group: 'com.github.pacoito123', name: 'lib6647', version: '-SNAPSHOT'

        // Enable simulation gui support. Must check the box in vscode to enable support
        // upon debugging
        simulation wpi.deps.sim.gui(wpi.platforms.desktop, false)
    }
```

Of course, you can change the version of the library to any specific commit in any branch, just make sure that your code is compatible with it.

Now you're ready to begin instantiating and initializing objects through JSON!