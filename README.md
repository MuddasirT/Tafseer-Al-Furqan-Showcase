# Tafseer Al-Furqan · تفسير الفرقان

**An ad-free Android app for studying the Quran in Arabic, English and Urdu.** Built by [Mohammad Muddasir](https://www.linkedin.com/in/muddasir107/).

A reader can open a surah, compare Arabic verses with English and Urdu translations and tafseer, listen to a recitation, and practice pronunciation word by word. The app remembers the last verse read.

## How an AI agent can help a reader

Compatible Android agents can use three structured [Android AppFunctions](https://developer.android.com/ai/appfunctions). The examples below show what each function does. Search results come from the app’s text, and the agent does not write new tafseer.

| A reader asks | Function | Result |
| --- | --- | --- |
| “Find Al-Fatihah.” | `searchQuran` | Matching chapters by name, number or meaning |
| “Where is mercy mentioned?” | `searchAyahs` | Verses matching the search term in English translations |
| “Where did I stop reading?” | `getLastRead` | The saved chapter and verse number |

## Android architecture

```mermaid
flowchart TD
    UI[Jetpack Compose] --> VM[HomeViewModel]
    VM --> R[QuranRepository]
    A[Compatible Android agent] --> F[QuranAppFunctionService]
    F --> R
    R --> D[Quran text and translations]
    R --> P[Saved reading position]
    VM --> M[Media3 player]
```

For example, a request to resume reading enters through `getLastRead()`. The service queries the repository on an I/O dispatcher and returns the saved surah and ayah. The caller receives a structured result without having to navigate the reading screen.

| Area | Implementation |
| --- | --- |
| Interface | Kotlin, Jetpack Compose and Material 3 |
| State and concurrency | MVVM, ViewModel, Coroutines, Flow and StateFlow |
| Audio | Media3 and ExoPlayer |
| Agent integration | Android AppFunctions with typed Kotlin inputs and results |
| Delivery | Gradle and GitHub Actions for tests, lint, APK builds, app bundles and internal Google Play releases |

## Development workflow

I configured a separate coding agent with instructions for planning changes, refactoring Compose screens and testing updates. It helps during development. The three reader-facing actions above run through Android AppFunctions.

## Project access and feedback

This public showcase documents the app’s design. It does not include the private application repository, an installable APK, or bundled texts, fonts and recordings.

For feedback, [open an issue](https://github.com/MuddasirT/Tafseer-Al-Furqan-Showcase/issues). For a text correction, include the surah, ayah, language and a reference for the proposed wording.
