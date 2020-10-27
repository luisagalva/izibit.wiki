## MacOS
* Show hidden files `command+shift+dot`

## Android

### Generate signing keystore

`$ keytool -genkeypair -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

Navigate to that directory by using the command $ cd /your/jdk/path and use the keytool command with sudo permission as shown below.

`$ sudo keytool -genkey -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`