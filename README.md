# MatchMate — Matrimonial Card Interface (iOS)

A beautifully designed iOS app that simulates a matrimonial matching experience, similar to Shaadi.com. Built with **SwiftUI**, **MVVM**, **Combine**, and **UserDefaults**-based persistence.

---

## ✨ Features

| Feature | Implementation |
|---|---|
| **API Integration** | `URLSession` + `Combine` publishers |
| **Match Cards** | SwiftUI cards with avatar, name, city, tagline |
| **Accept / Decline** | Animated action buttons → persistent status |
| **Offline Mode** | Cached data via `UserDefaults`, full offline support |
| **Filter Bar** | All / Pending / Accepted / Declined |
| **Stats Header** | Live counts per status |
| **Profile Detail** | Full-screen sheet with all user info |
| **Error Handling** | Network errors, retry mechanism, offline banner |
| **Design Pattern** | MVVM with `@ObservableObject` + Combine |
| **Image Loading** | Custom `ImageLoader` with `NSCache` (no 3rd party needed) |
| **Dark Mode** | Full support via semantic color assets |

---

## 🏗️ Architecture

```
MatchMate/
├── Models/
│   └── User.swift             # APIUser (Codable), MatchProfile, MatchStatus
├── ViewModels/
│   └── MatchViewModel.swift   # MVVM ViewModel (ObservableObject + Combine)
├── Views/
│   ├── ContentView.swift      # Root view: list, filter, toolbar
│   ├── MatchCardView.swift    # Reusable profile card
│   ├── StatsHeaderView.swift  # Stats pills + filter chips
│   ├── ProfileDetailView.swift # Full profile sheet
│   └── SupportingViews.swift  # Loading, empty state, banners
├── Services/
│   ├── APIService.swift       # URLSession + Combine network layer
│   └── NetworkMonitor.swift   # NWPathMonitor for connectivity
├── Persistence/
│   └── PersistenceController.swift # UserDefaults cache + status storage
└── Utilities/
    └── ImageLoader.swift      # Async image loading with NSCache
```

---

## 🎨 Design System

### Color Palette (add to Assets.xcassets)

| Token | Light | Dark |
|---|---|---|
| `AccentPink` | `#E84393` | `#FF6DB3` |
| `AccentBlue` | `#4A90D9` | `#6AAEF5` |
| `Background` | `#F5F4F9` | `#0F0F1A` |
| `CardBackground` | `#FFFFFF` | `#1C1C2E` |
| `TextPrimary` | `#1A1A2E` | `#F0EFF9` |
| `TextSecondary` | `#7A7A9A` | `#9A9AAA` |
| `Divider` | `#EDEDF5` | `#2C2C3E` |
| `AcceptBackground` | `#FFF0F6` | `#2E1A25` |
| `DeclineBackground` | `#FFF3F0` | `#2E1A1A` |
| `DeclineColor` | `#E05252` | `#FF7777` |

---

## 🚀 Getting Started

### Prerequisites
- Xcode 15+
- iOS 17+ deployment target
- Swift 5.9+

### Setup

1. **Clone the repo**
   ```bash
   git clone <your-repo-url>
   cd MatchMate
   ```

2. **Open in Xcode**
   ```bash
   open MatchMate.xcodeproj
   ```

3. **Add Color Assets** *(Required for UI to render correctly)*

   In Xcode:
   - Open `Assets.xcassets`
   - For each color in the table above, right-click → **New Color Set**
   - Name it exactly as shown (e.g. `AccentPink`)
   - Set **Appearances** to `Any, Dark`
   - Enter the hex values for light and dark

4. **Run the app**
   - Select a simulator (iPhone 15 or later recommended)
   - Press `Cmd+R`

---

## 📦 Libraries Used

| Library | Purpose |
|---|---|
| **SwiftUI** | All UI components and navigation |
| **Combine** | Reactive data flow (publishers, subscribers) |
| **URLSession** | Network API calls (no Alamofire needed) |
| **NWPathMonitor** (Network.framework) | Real-time connectivity monitoring |
| **NSCache** | In-memory image caching |
| **UserDefaults** | Persistent offline storage for profiles + statuses |

> **No third-party dependencies required.** The app is fully self-contained using Apple's native frameworks.

---

## 🔌 API

- **Endpoint:** `https://jsonplaceholder.typicode.com/users`
- **Method:** `GET`
- **Response:** Array of 10 user objects
- **Images:** `https://i.pravatar.cc/300?img={id}` (avatar placeholder service)

---

## 📱 Offline Mode

1. First launch fetches data from API and caches it in `UserDefaults`
2. Accept/Decline decisions are persisted immediately — even offline
3. A banner appears when offline, showing cached data is being used
4. When connectivity is restored, fresh data is fetched automatically
5. Previously set statuses are merged and preserved after re-fetch

---

## 🧪 Testing

The app is structured for easy unit testing:
- `MatchViewModel` can be instantiated with mock services
- `ProfileCache` is accessible via `ProfileCache.shared`
- `APIService` returns `AnyPublisher` — easily replaceable with mock publishers

---

## 📝 Notes

- Tap a card to open the full profile detail sheet
- Pull to refresh the list at any time
- Use the filter chips to browse by status
- The stats header shows live counts as you accept/decline
- Matches remember their status even after app restart

---

## 👨‍💻 Author

Built as part of the MatchMate iOS coding assignment.  
Architecture: **MVVM** | Framework: **SwiftUI + Combine** | Persistence: **UserDefaults**
