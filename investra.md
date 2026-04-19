### generate kaystore
keytool -genkeypair -v \                                                            
-keystore investra-release.keystore \
-alias investra-key \
-keyalg RSA \
-keysize 2048 \
-validity 10000

### Password
bZb7gxdvdq29dvhr0MCF

### generate fingerprint
keytool -list -v -keystore android/app/investra-release.keystore -alias investra-key

#### Release Build

cd android
./gradlew clean
./gradlew bundleRelease    


 

