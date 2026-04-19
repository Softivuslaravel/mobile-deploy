<!-- @format -->

### generate kaystore

keytool -genkeypair -v \  
-keystore investra-release.keystore \
-alias investra-key \
-keyalg RSA \
-keysize 2048 \
-validity 10000

### Password

bZb7gxdvdq29dvhr0MCF

### add to ./android/gradle.properties
MYAPP_UPLOAD_STORE_FILE=investra-release.keystore
MYAPP_UPLOAD_KEY_ALIAS=investra-key
MYAPP_UPLOAD_STORE_PASSWORD=bZb7gxdvdq29dvhr0MCF
MYAPP_UPLOAD_KEY_PASSWORD=bZb7gxdvdq29dvhr0MCF

### add to ./src/build.gradle
signingConfigs {
    debug {
        storeFile file('debug.keystore')
        storePassword 'android'
        keyAlias 'androiddebugkey'
        keyPassword 'android'
    }
    release {
        storeFile file(MYAPP_UPLOAD_STORE_FILE)
        storePassword MYAPP_UPLOAD_STORE_PASSWORD
        keyAlias MYAPP_UPLOAD_KEY_ALIAS
        keyPassword MYAPP_UPLOAD_KEY_PASSWORD
    }
}

### generate fingerprint

keytool -list -v -keystore android/app/investra-release.keystore -alias investra-key

#### Release Build

cd android
./gradlew clean
./gradlew bundleRelease
