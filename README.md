# AgroLens — Android application

AgroLens is a native Android application for exploring agricultural producer prices in Kazakhstan. It is a Kotlin + Jetpack Compose adaptation of the supplied Flask/Python project **FAOSTAT-Agro-Price-Analyzer**.

## Main capabilities

- Catalog of 58 agricultural products from the bundled FAOSTAT producer-price dataset.
- Search through the product catalog and a locally saved favorites list.
- Historical price dynamics and a linear trend chart.
- Moving-average calculation with a configurable window.
- Linear-regression forecast for 1–10 future years.
- Descriptive statistics: count, mean, median, minimum, maximum and standard deviation.
- Model evaluation with MSE and R² on a deterministic hold-out subset.
- Pearson correlation between the selected product and additional products.
- Local analysis history (up to 30 recent parameter sets).
- Local account registration/sign-in screen and an in-app “About” section.

## Technology

- Kotlin
- Android SDK / Android Studio
- Jetpack Compose + Material 3
- Local CSV asset and SharedPreferences storage
- No server, Firebase project, Supabase project or payment provider is required to run this demo version.

## Dataset

The app bundles `app/src/main/assets/faostat_prices_kazakhstan.csv`, extracted from the source archive supplied with the project. It contains 1,109 Kazakhstan producer-price observations for 58 products, covering 1994–2022. The source file is the FAOSTAT `Producer Prices` dataset snapshot included in the uploaded project (file dated 24 May 2024). It is an offline historical snapshot, not a live feed.

Prices are labelled as USD per tonne in the original Flask application. The values are used as supplied by the source file.

## Open in Android Studio

1. Unzip the delivered `AgroLens-AndroidStudio.zip` archive.
2. In Android Studio choose **Open** and select the extracted `AgroLensAndroid` folder (the one containing `settings.gradle.kts`).
3. Allow Android Studio to download the Android Gradle Plugin and Maven dependencies, then run **Sync Project with Gradle Files**.
4. Use JDK 17 and install Android SDK Platform 35 (or the SDK level requested by Android Studio).
5. Run the `app` configuration on an emulator or Android device.

The project uses Android Gradle Plugin 8.7.3 and Kotlin 2.0.21. A local Android SDK/build environment was not available during preparation, so the APK has not been built or runtime-tested here. Build and test it in Android Studio before submitting.

## Application identity

- Display name: **AgroLens**
- Application ID: **`com.agrolens.agroanalytics`**
- Custom vector launcher icon: `app/src/main/res/drawable/ic_agrolens.xml`
- “About application” section: Profile → О приложении

Before submission, replace **“Укажите ФИО студента”** in the About section with the actual author name(s). If two students work on the project, list both.

## Important implementation notes

- The local profile is a coursework/demo feature. It stores the account verifier and session on the device; it is not a production authentication service and does not synchronize users between devices.
- No payment is processed. The original web app’s simulated subscription/payment route was not ported as a real payment feature.
- Forecasts are estimates produced by a simple linear model. They should not be described as guaranteed market prices.
- Analysis history and favorites are stored locally and will not be shared across devices.

## Before coursework submission

The uploaded course requirements ask for more than an Android Studio source folder. Complete the following items yourself:

- Put the final project in a separate GitHub repository and add the correct number of contributors (one or two).
- Replace the author placeholder in the app and update this README with the students’ names.
- Build and test the APK; publish it under GitHub **Releases**.
- Add several screenshots to the repository README.
- Prepare the report in `.docx` using Satbayev University formatting.
- Prepare the presentation in `.pptx` with original design and a screen recording that demonstrates the main user flows.
- Upload the report and presentation to the relevant Microsoft Teams assignment before the deadline.

See `COURSEWORK_CHECKLIST.md` for a requirement-by-requirement checklist.
