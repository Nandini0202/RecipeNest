# RecipeNest

RecipeNest is an Android app built with Java and Gradle.

## Local configuration

The app uses a Spoonacular API key for recipe requests. Add your key to the root
`local.properties` file (alongside your Android SDK setting):

```properties
spoonacularApiKey=YOUR_SPOONACULAR_API_KEY
```

`local.properties` is machine-specific and is intentionally excluded from
version control. The Android app's Firebase configuration is in
`app/google-services.json`.

## Build

Open the project in Android Studio or run `gradlew.bat assembleDebug` on Windows.
