## MacOs
* Mostrar archivos ocultos `command+shift+punto`

## Android

### Generate signing keystore
`$ keytool -genkeypair -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

Navega al directorio donde se encuentra tu carpeta bin del usando el comando0 `$ cd /your/jdk/path` y usa el comando keytool con permiso sudo como se muestra a continuación.

`$ sudo keytool -genkey -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

https://reactnative.dev/docs/signed-apk-android#generating-an-upload-key