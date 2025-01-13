## 🏗️ **Project Architecture**

CocoaNews is built with modern iOS development practices to demonstrate efficient and scalable architecture. Below is an overview of the key components and design patterns used in the project.

---

### 🎯 **Overall Structure**

The app follows the **MVVM (Model-View-ViewModel)** design pattern, ensuring separation of concerns between the UI, business logic, and data management. This structure promotes maintainability, testability, and clarity.

```
CocoaNews
├── AppConfig
│   ├── Assets.xcassets
└── Source
    ├── Configuration
    │   └── Unleash
    ├── Data
    ├── Extensions
    ├── Model
    ├── Network
    │   └── NewsAPI
    │       ├── Endpoints
    │       ├── Rx
    │       └── Services
    └── UI
        ├── HomePage
        │   ├── Featured News
        │   │   ├── SwiftUI
        │   │   │   └── Cells
        │   │   └── UIKit
        │   │       └── Cells
        │   └── General News
        │       └── Cells
        └── SplashScreen
```

---

<details>
   <summary>App Metadata</summary>
Provides static information about the app (e.g., version numbers) to decouple business logic from static calls to `Bundle` and enable dependency injection.

---

### Structure

#### Protocol: `AppMetadataProvider`
Defines the contract for app metadata retrieval.

**Properties:**
- `bundleVersion: Int` - Returns the app's bundle version.

#### Implementation: `DefaultAppMetadata`
Concrete implementation retrieving data from `Bundle.main`.

```swift
class DefaultAppMetadata: AppMetadataProvider {
    var bundleVersion: Int {
        Int(Bundle.main.infoDictionary?["CFBundleVersion"] as? String ?? "0") ?? 0
    }
}
```

---

### Examples

#### Business Logic
```swift
class MyBusinessLogic {
    private let appMetadata: AppMetadataProvider
    
    init(appMetadata: AppMetadataProvider) {
        self.appMetadata = appMetadata
    }
    
    func executeLogic() {
        if appMetadata.bundleVersion > 10 {
            // Perform actions
        }
    }
}

let metadataProvider = DefaultAppMetadata()
let businessLogic = MyBusinessLogic(appMetadata: metadataProvider)
businessLogic.executeLogic()
```

#### Testing
```swift
class MockAppMetadata: AppMetadataProvider {
    var bundleVersion: Int = 20
}

let mockMetadata = MockAppMetadata()
let businessLogic = MyBusinessLogic(appMetadata: mockMetadata)
businessLogic.executeLogic()
```
</details>

<details>
   <summary>Data Layer</summary>
   TBD
</details>

<details>
   <summary>Model Layer</summary>
   TBD
</details>

<details>
   <summary>Network Layer</summary>
   TBD
</details>

<details>
   <summary>Configuration Layer</summary>
   TBD
</details>

<details>
   <summary>UI Layer</summary>
   TBD
</details>

---

### 🧪 **Testing**

TBD

---

This architecture promotes modularity, testability, and easy maintainability, which are essential for scaling the app and adding new features over time. 