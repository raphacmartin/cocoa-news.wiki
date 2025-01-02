# Project Setup

This guide provides step-by-step instructions to set up the **CocoaNews** project on your local machine. Follow these steps to clone the repository, configure dependencies, and run the app.

---

## 🛠 **Prerequisites**

Before setting up the project, ensure you have the following tools installed:  

1. **Xcode**  
   - Version: 14.0 or later  
   - [Download Xcode](https://developer.apple.com/xcode/)  

2. **macOS**  
   - Version: macOS Ventura or later  

3. **Swift**  
   - Version: 5.7 or later (bundled with Xcode 14.0)  

4. **NewsAPI Key**  
   - Sign up at [NewsAPI](https://newsapi.org/) to get an API key.  

5. **Unleash Instance**
   - Ensure a running Unleash instance, either locally (see [Unleash Setup](#setting-up-unleash-with-docker)) or on a remote server.

---

## 📥 **Cloning the Repository**

1. Open Terminal.  
2. Navigate to the directory where you want to clone the project.  
3. Run the following command:  

   ```
   git clone https://github.com/YourUsername/CocoaNews.git
   ```  

4. Navigate to the project folder:  

   ```
   cd CocoaNews
   ```  

---

## 📦 **Installing Dependencies**

If the project uses a dependency manager like CocoaPods or Swift Package Manager (SPM), follow these instructions:

### For CocoaPods:  
1. Install CocoaPods if you don’t already have it:  

   ```
   sudo gem install cocoapods
   ```  

2. Install the project dependencies:  

   ```
   pod install
   ```  

3. Open the `.xcworkspace` file:  

   ```
   open CocoaNews.xcworkspace
   ```  

### For Swift Package Manager (SPM):  
Dependencies are automatically resolved when you open the project in Xcode.  

---

## 🔑 **Configuring the NewsAPI Key**

1. Open Xcode and select the **CocoaNews** project in the project navigator.  
2. Navigate to the **Edit Scheme** menu by clicking on the scheme selector (next to the build/run buttons) and selecting **Edit Scheme...**.  
3. Under **Run** on the left menu, select the "Arguments" tab and find the **Environment Variables** section.  
4. Add the following environment variables:  

   - **NEWS_API_KEY**: Your NewsAPI key.  
   - **NEWS_API_URL**: The base URL for the NewsAPI (`https://newsapi.org/v2/`).  

![enviroment-variables](https://github.com/user-attachments/assets/70533c6f-0929-430c-9bc2-2aa4568b2819)

   Example configuration:  

```
NEWS_API_KEY = your_api_key_here
NEWS_API_URL = https://newsapi.org/v2/
```
---

## 🏳️ **Setting Up Unleash with Docker**

To use **Unleash** for feature flagging in CocoaNews, you can quickly set it up using Docker. Follow these steps to clone the official Unleash repository and run it locally.

---

### 📥 **Cloning the Unleash Repository**

1. Open Terminal.  
2. Navigate to the directory where you want to clone the Unleash repository.  
3. Run the following command:  

   ```
   git clone https://github.com/Unleash/unleash-docker.git
   ```  

4. Navigate to the Unleash Docker folder:  

   ```
   cd unleash-docker
   ```  

---

### ▶️ **Starting the Unleash Container**

1. Ensure Docker is installed and running on your machine.  
   - [Download Docker](https://www.docker.com/products/docker-desktop) if you haven’t already.  

2. Run the following command to start the container:  

   ```
   docker-compose up
   ```  

3. Once the container is up, the Unleash dashboard will be accessible at:  
   ```
   http://localhost:4242/
   ```  

4. Log in using the default credentials:  
   - **Username:** `admin`  
   - **Password:** `unleash4all`  

---

### 🔑 **Configuring Unleash in CocoaNews**

1. Open the Unleash dashboard and create a new project for CocoaNews.  
2. Create a new **Boolean Feature Flag**:
   - **Feature Flag Name**: `useSwiftUI`
   - This flag will control whether CocoaNews uses SwiftUI for certain views or UIKit.
   - Make sure to enable the flag in the desired enviroment (Development, for example)

![Screenshot 2025-01-02 at 18 27 23](https://github.com/user-attachments/assets/899a89c3-6be1-4f8a-a3fc-523b9d8fc8cf)

3. Take note of the **API URL** and **Client Key** for your Unleash instance.  

4. Add the following environment variables to the **Run Scheme** in Xcode (refer to the "Configuring the NewsAPI Key" section for instructions):
   - **UNLEASH_API_URL**: `http://localhost:4242/api`
   - **UNLEASH_CLIENT_KEY**: Your Unleash Client Key (for development enviroment, the defautl value is "default:development.unleash-insecure-frontend-api-token")

   Example:
   ```
   UNLEASH_API_URL = http://localhost:4242/api
   UNLEASH_CLIENT_KEY = your_client_key_here
   ```

---

### 🛑 **Stopping the Unleash Container**

To stop the running container, press `Ctrl + C` in the terminal where the `docker-compose up` command was run, or use:  

```
docker-compose down
```

---

This setup allows you to experiment with feature flagging in your CocoaNews project using Unleash. You can toggle the `useSwiftUI` feature flag in the Unleash dashboard to dynamically control which parts of the app use SwiftUI. If you encounter any issues, refer to the [Unleash documentation](https://docs.getunleash.io/).

---

## ▶️ **Running the Project**

1. Open the project in Xcode using the `.xcworkspace` file (if applicable).  
2. Select a simulator or connect a physical device.  
3. Build and run the project by clicking the **Run** button (▶️) or pressing `Cmd + R`.  

---

## ⚙️ **Troubleshooting**

### Common Issues:  

1. **Missing Enviroment Variables**  
   - Ensure you’ve added the variables mentioned in the [Configuring the NewsAPI Key](#configuring_the_newsapi_key) and [Unleash Setup](#setting-up-unleash-with-docker) sections

2. **Build Errors**  
   - Verify that all dependencies are installed.  
   - Clean the project and rebuild:  

     ```
     Cmd + Shift + K (Clean)  
     Cmd + B (Build)  
     ```  

3. **API Limit Reached**  
   - The free tier of NewsAPI has usage limits. Monitor your API calls.

---

If you encounter issues not covered here, feel free to open an [issue on GitHub](https://github.com/raphacmartin/cocoa-news/issues).  