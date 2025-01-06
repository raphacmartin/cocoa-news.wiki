## 📱 **App Features**

CocoaNews demonstrates several key features to showcase integration with news APIs, feature flagging, and modern iOS development practices.

---

### 🔦 **Feature Flags with Unleash**

CocoaNews utilizes **Unleash** for managing feature flags, providing dynamic control over which features are available at runtime. Key flags include:

- **useSwiftUI**: This flag controls whether the app uses SwiftUI for certain views or UIKit. Toggling this flag allows testing different UI frameworks without modifying the code.
  
You can enable or disable features by changing the flag values in the Unleash dashboard.

---

### 📰 **NewsAPI Integration**

CocoaNews consumes the **NewsAPI** to display real-time news articles from various sources. The app fetches headlines and article details based on selected categories, such as Business, Entertainment, Health, etc. Key features include:

- Fetching headlines by category
- Displaying articles in cards on the home screen
- A detailed view to read the full article

---

### 🧑‍🤝‍🧑 **User Preferences**

CocoaNews allows users to select their favorite news categories. These preferences are saved to local storage and used to personalize the home screen. Users can:

- Choose from categories like Business, Technology, Sports, etc.
- Display a horizontal list of the latest headlines based on their preferences
- View "See All" to explore more articles in a selected category

![Mockups and Diagrams of how session and favorites works](https://github.com/user-attachments/assets/a426fd8e-e745-4da2-b5c4-9fdc5716343c)

---

### 🌟 **Future Enhancements**

- **Push Notifications**: We plan to implement push notifications for breaking news and headlines based on user preferences.
- **Dark Mode**: CocoaNews will soon support dark mode for a better reading experience during nighttime.
- **Search**: A search feature is being considered to allow users to find articles based on keywords.
- **Internationalization**: Support to multiple languages and regions. Using the language settings of the user's device to fetch localized news headlines and articles.

---

Feel free to explore the app's features and learn how different functionalities are implemented in the codebase. If you would like to contribute or suggest new features, check out our [GitHub Repository](https://github.com/raphacmartin/cocoa-news).