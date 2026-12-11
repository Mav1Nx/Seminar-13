# RetrofitLab - GitHub users with Retrofit (Seminar 13, Lecture 20)

One screen, ten items. Kotlin, Jetpack Compose, Retrofit 2.9.0 + Gson, OkHttp logging 4.10.0.

## What is real and what is not (read first)
* The app **builds** (`assembleDebug` and `assembleRelease`). It was **never run on a phone or emulator**: this PC has no
  hardware acceleration for the Android emulator.
* All checks are 18 automated tests (Robolectric + a local MockWebServer that plays GitHub). Two real GitHub answers
  (`GET /users?per_page=5`, `GET /users/octocat`) are saved in `app/src/test/resources` and parsed by the tests.
* Screenshots in `screenshots/` are renders of the Compose screens made by the tests, not photos of a device.
* **Not done, you must do it yourself:** the 40-second demo video, the private GitHub repository in the TTPU organization
  (teacher invited), real Logcat output, real airplane mode, the real SecurityException (see item 5), and the optional Moshi part.

```
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```
(Gradle needs a JDK that contains `jlink`, for example a full JDK 17. The JetBrains runtime in IntelliJ does not have it.)

## Items
| # | Item | Where | Check |
|---|---|---|---|
| 1 | retrofit 2.9.0, converter-gson 2.9.0, logging-interceptor 4.10.0, INTERNET | `app/build.gradle.kts`, `AndroidManifest.xml` | `Item1DependenciesTest` |
| 2 | `User` with `@SerializedName("avatar_url")`, extra keys ignored, typo gives null | `data/User.kt`, `ui/DemosScreen.kt` | `Item2ModelTest` |
| 3 | `GitHubService`: `users()` and `user(@Path login)` | `net/GitHubService.kt` | `Item3to6ServiceTest` |
| 4 | builder with `baseUrl` + `GsonConverterFactory` | `net/ApiInstance.kt` | `Item3to6ServiceTest` |
| 5 | `LaunchedEffect` -> `vm.load()` -> `StateFlow<List<User>>` -> `LazyColumn(key = id)` | `ui/UsersViewModel.kt`, `ui/UsersScreen.kt` | `Item5to7and10UiTest` |
| 6 | `@Query("per_page")` = 5, tap a login -> `@Path` call, id + avatarUrl under it | same | `Item3to6ServiceTest`, UI test |
| 7 | `UiState`: Loading / Success / Error | `ui/UsersViewModel.kt` | UI test |
| 8 | `ApiInstance.createService(...)`, built once (`by lazy`) | `net/ApiInstance.kt` | `Item8SingleBuilderTest` |
| 9 | logging: debug BASIC, release NONE, optional `AuthInterceptor` + HEADERS | `net/ApiInstance.kt` | `Item9LoggingTest` |
| 10 | `safeApiCall` -> `ApiResult`, Retry, n = 3 -> Wi-Fi settings, 404 button | `net/ApiResult.kt`, `ui/` | UI test |

## Findings (what I saw, not what the sheet predicted)
* **Item 2 (typo):** with a misspelled property `avatarUrll` and no annotation, Gson does not crash and leaves the value `null`,
  even though Kotlin says `String` (non-null). The Demos tab shows `avatarUrll = null`; the fixed class shows the real URL.
* **Item 4 (trailing slash):** `baseUrl("https://api.github.com/api/v3")` throws
  `IllegalArgumentException: baseUrl must end in /: https://api.github.com/api/v3`.
  But plain `https://api.github.com` (no path) does **not** crash: OkHttp reads it as `https://api.github.com/`.
  So the crash from the sheet only happens when the base URL has a path. The Demos tab has a button for each case.
* **Item 5 (INTERNET line removed):** I did **not** run this. On a real device the exception is expected to be
  `java.lang.SecurityException` ("Permission denied (missing INTERNET permission?)"). Please check it on your phone and keep this line only if it matches.
* **Item 10:** `failedTries` counts failed loads in a row. At 3 the Retry button is hidden and "Open Wi-Fi settings"
  (`Settings.ACTION_WIFI_SETTINGS`) is shown. A successful load sets it back to 0. The 404 debug button does not count as a failed load.
* **Item 8:** `Item8SingleBuilderTest` searches all `.kt/.kts/.md/.xml` files and finds the builder in exactly one place: `ApiInstance.kt`.
* **Item 9 output (from the test, MockWebServer instead of GitHub):**
  ```
  BASIC:   --> GET http://127.0.0.1:12831/users?per_page=5
           <-- 200 OK http://127.0.0.1:12831/users?per_page=5 (2ms, 2-byte body)
  NONE:    nothing logged
  HEADERS: Authorization: Bearer fake-token
  ```

## Demo video (max 40 s) - NOT RECORDED
<details>
<summary>Video and exact scenario (expand)</summary>

**Video: none yet.** Record it on your phone or emulator and put the file or link here.

Scenario to record, step by step:
1. **Happy path:** open the app. A progress circle shows, then 5 logins appear. Tap `defunkt`: id and avatarUrl appear under it.
2. **Failure path:** turn airplane mode ON, open the app (or tap Retry). "No network" and **Retry** show. Tap Retry. It fails again (n = 2).
   Tap Retry again (n = 3): Retry disappears and **Open Wi-Fi settings** shows. Tap it: the Wi-Fi settings screen opens.
3. **Recovery path:** airplane mode OFF, go back, open the app and load again: the list loads and n is back to 0.
4. **404:** tap "Debug: call unknown user": "Server error: 404".
5. **Optional:** the Authorization header with Level.HEADERS in Logcat (AuthInterceptor is in the code, Moshi is not done).
</details>

## How a call travels (my explanation, for this repo)
```
UsersScreen            LaunchedEffect(Unit) { vm.load() }        - the screen never calls the API itself
  -> UsersViewModel    viewModelScope.launch { safeApiCall { service.users(5) } }
  -> GitHubService     an interface. Retrofit made the real class at runtime in ApiInstance.createService()
  -> Retrofit          reads @GET("/users") and @Query("per_page") on users(perPage) and builds the request:
                       GET https://api.github.com/users?per_page=5    (baseUrl comes from ApiInstance and ends with "/")
  -> OkHttpClient      one shared client from ApiInstance.buildClient(). The request goes through its interceptor chain:
                       AuthInterceptor (optional, adds Authorization) -> HttpLoggingInterceptor (BASIC in debug, NONE in release)
  -> network / server  the HTTP request is sent and the HTTP answer comes back
  -> OkHttpClient      the logging interceptor sees the status and the time on the way back
  -> Converter         GsonConverterFactory turns the JSON body into List<User> (avatar_url -> avatarUrl, other keys ignored)
  -> Retrofit          the suspend function returns List<User>
  -> safeApiCall       the list becomes ApiResult.Success. HttpException (404, 500) becomes HttpError, IOException becomes NetworkError
  -> UsersViewModel    sets StateFlow<UiState>: Success / Error("No network") / Error("Server error: 404"), and failedTries for Retry
  -> UsersScreen       collectAsStateWithLifecycle() redraws: list, progress circle, or message + buttons
```
