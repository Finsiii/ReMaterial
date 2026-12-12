
<div align="center">

# ReMaterial

**Rethink Waste. Rediscover Value.**

An AI-powered Android platform designed to transform
discarded materials into meaningful opportunities through
intelligent material analysis, artisan collaboration,
and a circular economy marketplace.

<br/>

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material_3-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)

![Version](https://img.shields.io/badge/version-0.1.0-52796f?style=flat-square)
![Min SDK](https://img.shields.io/badge/minSDK-26-3DDC84?style=flat-square)
![Target SDK](https://img.shields.io/badge/targetSDK-36-3DDC84?style=flat-square)
![Status](https://img.shields.io/badge/status-in_development-orange?style=flat-square)

[Overview](#overview) ·
[Features](#features) ·
[Architecture](#architecture) ·
[Getting Started](#getting-started)

</div>

---

## Overview

ReMaterial is a native Android application that bridges
artificial intelligence, sustainable consumption, and
local creative industries.

Rather than treating discarded materials as waste,
ReMaterial explores their potential as resources for
new products. Through AI-assisted material analysis,
users can discover reuse possibilities, explore product
recommendations, collaborate with artisans, and access
a dedicated marketplace.

The platform brings together three interconnected
participants: users, artisans, and sellers.

> Waste is not the end of a material's journey.
> It is the beginning of another possibility.

## Features

### Intelligent Material Analysis

- Camera-based material scanning.
- AI-assisted visual analysis.
- Material reuse and upcycling recommendations.
- Safety-aware product recommendations.
- AI-powered analysis refinement.
- Material analysis history.

### Production & Artisan Collaboration

- Transform material recommendations into product drafts.
- Explore nearby artisans.
- Connect product requirements with artisan capabilities.
- Consider required materials, tools, and skills.
- Manage production requests.

### Circular Economy Marketplace

- Explore products within the ReMaterial ecosystem.
- Dedicated marketplace interface.
- Buyer information and delivery address management.
- Order management.
- Dedicated seller workspace.

### Multi-Role Experience

ReMaterial provides distinct experiences tailored to
each participant within the ecosystem.

| Role | Responsibilities |
| :--- | :--- |
| User | Scan materials, explore recommendations, request production, and browse products. |
| Artisan | Access a dedicated workspace for material transformation and production. |
| Seller | Access a dedicated workspace for marketplace activities. |

### Native Android Experience

- Modern declarative UI with Jetpack Compose.
- Material 3 design principles.
- Custom design system.
- Animated navigation transitions.
- Edge-to-edge interface.
- Lifecycle-aware state management.
- Persistent local data and preferences.

## How It Works

```mermaid
flowchart TD
    A["Discarded Materials"] --> B["Camera Scan"]
    B --> C["AI Material Analysis"]
    C --> D["Safety Evaluation"]
    D --> E["Product Recommendations"]
    E --> F["Production Draft"]
    F --> G["Artisan Collaboration"]
    G --> H["Product Transformation"]
    H -.-> I["Circular Marketplace"]

    style A fill:#334155,color:#fff,stroke:none
    style B fill:#475569,color:#fff,stroke:none
    style C fill:#6750a4,color:#fff,stroke:none
    style D fill:#a16207,color:#fff,stroke:none
    style E fill:#52796f,color:#fff,stroke:none
    style F fill:#52796f,color:#fff,stroke:none
    style G fill:#354f52,color:#fff,stroke:none
    style H fill:#2d6a4f,color:#fff,stroke:none
    style I fill:#1b4332,color:#fff,stroke:none
```

The ReMaterial concept connects material discovery,
intelligent recommendations, and local production
within a unified mobile experience.

## Technology Stack

| Category | Technology |
| :--- | :--- |
| Language | Kotlin |
| Platform | Native Android |
| UI Framework | Jetpack Compose |
| Design System | Material 3 |
| Dependency Injection | Dagger Hilt |
| Local Database | Room |
| Preferences | Jetpack DataStore |
| Networking | Ktor Client, OkHttp |
| Serialization | Kotlinx Serialization |
| Asynchronous Processing | Kotlin Coroutines |
| State Management | ViewModel, Lifecycle |
| Navigation | Navigation Compose |
| Camera | CameraX |
| Image Loading | Coil |
| Icons | Lucide |
| Artificial Intelligence | Vision & Refinement Models |
| Build System | Gradle Kotlin DSL |
| Code Generation | KSP |
| Testing | JUnit, Turbine, Ktor Mock |

## Architecture

ReMaterial follows a feature-oriented architecture
with separation between presentation, domain logic,
and data-related responsibilities.

The application uses ViewModels for UI state management,
Hilt for dependency injection, and Kotlin Coroutines
for asynchronous operations.

```mermaid
flowchart TD
    UI["Presentation Layer<br/>Jetpack Compose"]
    VM["ViewModels<br/>UI State & Events"]
    DOMAIN["Domain Logic<br/>Models & Business Rules"]
    DATA["Data & Integration Layer"]

    UI --> VM
    VM --> DOMAIN
    DOMAIN --> DATA

    DATA --> ROOM[("Room Database")]
    DATA --> PREF["DataStore"]
    DATA --> API["AI Services"]

    HILT["Dagger Hilt"] -.-> VM
    HILT -.-> DATA

    style UI fill:#6750a4,color:#fff,stroke:none
    style VM fill:#526d82,color:#fff,stroke:none
    style DOMAIN fill:#354f52,color:#fff,stroke:none
    style DATA fill:#52796f,color:#fff,stroke:none
    style ROOM fill:#334155,color:#fff,stroke:none
    style PREF fill:#334155,color:#fff,stroke:none
    style API fill:#334155,color:#fff,stroke:none
    style HILT fill:#a16207,color:#fff,stroke:none
```

## Project Structure

```text
ReMaterial/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/rematerial/app/
│   │   │   │   ├── core/
│   │   │   │   ├── feature/
│   │   │   │   │   ├── analysis/
│   │   │   │   │   ├── artisan/
│   │   │   │   │   ├── home/
│   │   │   │   │   ├── identity/
│   │   │   │   │   ├── marketplace/
│   │   │   │   │   ├── production/
│   │   │   │   │   └── seller/
│   │   │   │   └── MainActivity.kt
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── gradle/
├── scripts/
├── build.gradle.kts
├── gradle.properties
├── settings.gradle.kts
├── gradlew
└── gradlew.bat
```

### Feature Modules

| Feature | Description |
| :--- | :--- |
| `analysis` | Material scanning, AI analysis, and recommendations. |
| `artisan` | Dedicated artisan workspace. |
| `home` | Main user dashboard and feature entry points. |
| `identity` | User identity, sessions, and role-based navigation. |
| `marketplace` | Marketplace, buyer accounts, and orders. |
| `production` | Product drafts and production workflows. |
| `seller` | Dedicated seller workspace. |
| `core` | Shared models, design system, and reusable components. |

## Getting Started

### Prerequisites

Ensure that your development environment includes:

- Android Studio with Android SDK 36 support.
- Java Development Kit 17.
- Android SDK 36.
- Android Build Tools 36.1.0.
- Git.
- Android device or emulator running API 26 or later.

A physical Android device is recommended for testing
camera-based material analysis.

### 1. Clone the Repository

```bash
git clone https://github.com/Finsiii/ReMaterial.git
cd ReMaterial
```

### 2. Open the Project

1. Launch Android Studio.
2. Select **Open Project**.
3. Navigate to the ReMaterial directory.
4. Allow Gradle synchronization to complete.
5. Install any required Android SDK components.

### 3. Build the Application

Linux / macOS:

```bash
chmod +x gradlew
./gradlew assembleDebug
```

Windows:

```powershell
.\gradlew.bat assembleDebug
```

The generated debug APK can be found at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

### 4. Install and Run

Connect an Android device with USB debugging enabled,
or start an Android emulator.

```bash
./gradlew installDebug
```

Alternatively, run the application directly from
Android Studio.

## Application Configuration

| Property | Value |
| :--- | :--- |
| Application Name | ReMaterial |
| Application ID | `com.rematerial.app` |
| Version Name | `0.1.0` |
| Version Code | `1` |
| Minimum SDK | 26 (Android 8.0) |
| Compile SDK | 36 |
| Target SDK | 36 |
| JVM Target | 17 |

## AI Integration

ReMaterial includes configuration for two AI capabilities:

- **Vision Analysis** — visual understanding and
  interpretation of material images.
- **Refinement** — further processing of analysis
  results and recommendations.

AI service configuration is managed through Android
BuildConfig fields defined in `app/build.gradle.kts`.

| Configuration | Purpose |
| :--- | :--- |
| `AI_API_BASE_URL` | AI service endpoint. |
| `AI_VISION_MODEL` | Visual analysis model. |
| `AI_REFINEMENT_MODEL` | Analysis refinement model. |

AI-powered features require a working internet
connection and access to the configured service.

Never commit private API credentials, signing
credentials, or other sensitive configuration
to the repository.

## Permissions

ReMaterial declares the following Android permissions:

| Permission | Purpose |
| :--- | :--- |
| `CAMERA` | Capture material images for analysis. |
| `INTERNET` | Communicate with remote services. |
| `ACCESS_COARSE_LOCATION` | Support location-aware experiences. |

The application disables cleartext network traffic
and Android application backup in its manifest.

## Testing

Run local unit tests:

```bash
./gradlew testDebugUnitTest
```

Run instrumented tests with a connected device
or emulator:

```bash
./gradlew connectedDebugAndroidTest
```

Run Android lint checks:

```bash
./gradlew lintDebug
```

## Release Build

ReMaterial supports release signing through a local
`keystore.properties` file or environment variables.

Available environment variables:

```text
REMATERIAL_KEYSTORE_FILE
REMATERIAL_KEYSTORE_PASSWORD
REMATERIAL_KEY_ALIAS
REMATERIAL_KEY_PASSWORD
REMATERIAL_KEYSTORE_TYPE
```

Build the release APK:

```bash
./gradlew assembleRelease
```

Build an Android App Bundle:

```bash
./gradlew bundleRelease
```

Release builds enable code minification and
resource shrinking.

Keep all signing credentials outside version control.

## Sustainability Vision

ReMaterial explores how technology can contribute
to a more sustainable and resource-conscious society.

The project is built around four principles:

- **Reduce** — reconsider unnecessary material waste.
- **Reuse** — discover alternative uses for existing materials.
- **Recreate** — transform discarded resources into new products.
- **Reconnect** — connect communities, artisans, and consumers.

The long-term vision is to make circular economy
participation more accessible through intelligent
digital experiences.

## Roadmap

Potential future improvements:

- [ ] Expanded material recognition capabilities.
- [ ] Improved AI recommendation accuracy.
- [ ] Advanced artisan capability matching.
- [ ] Environmental impact estimation.
- [ ] Material lifecycle tracking.
- [ ] Expanded marketplace functionality.
- [ ] Improved accessibility and localization.
- [ ] Production-ready infrastructure.

## Disclaimer

AI-generated material analysis and product
recommendations are intended to support informed
decision-making.

They do not replace professional material inspection,
hazard assessment, or expert safety evaluation.

Users should verify material suitability before
handling, processing, or transforming potentially
hazardous materials.

## Contributing

Ideas, feedback, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

```bash
git checkout -b feature/your-feature
git commit -m "feat: add new functionality"
git push origin feature/your-feature
```

## Author

**Finsiii**

[![GitHub](https://img.shields.io/badge/GitHub-Finsiii-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Finsiii)

---

<div align="center">

### ReMaterial

**Less Waste. More Possibilities.**

Designed for a world where materials deserve
a second chance.

<br/>

![Made with Kotlin](https://img.shields.io/badge/Made_with-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Powered by AI](https://img.shields.io/badge/Powered_by-AI-6750A4?style=flat-square)
![Built for Sustainability](https://img.shields.io/badge/Built_for-Sustainability-2d6a4f?style=flat-square)

If you believe in the vision behind ReMaterial,
consider giving this repository a star.

</div>
