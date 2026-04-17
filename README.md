# Study Timer Chrome Extension ⏳

A lightweight and efficient productivity tool built as a Chrome Extension. This project focuses on helping users maintain focus through a persistent study timer and an integrated task list, utilizing modern **Manifest V3** standards.

## 🚀 Key Features
* **Persistent Background Timer:** Uses `chrome.alarms` to ensure the timer continues running even if the browser popup is closed.
* **Task Management:** Add and manage study tasks directly within the extension interface.
* **Real-Time Sync:** Synchronizes timer state between the background script and the popup UI.
* **Customizable Options:** Personalize the extension experience, such as setting a user name, via the options page.
* **Desktop Notifications:** Receives periodic notifications (e.g., every 25 minutes) to remind you to stay focused or take breaks.
* **Manifest V3:** Built following the latest Chrome Extension security and performance standards.

## 🛠 Tech Stack
* **Core:** JavaScript (ES6+), HTML5, CSS3.
* **APIs:** Chrome Extension API (Storage, Alarms, Notifications, Runtime).
* **Architecture:** Event-driven background service worker with a popup-based UI.

## 📦 Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/oleksandrivanyshyn/extension-chrome-study-timer.git
    ```
2.  **Load the extension in Chrome:**
    * Open Chrome and navigate to `chrome://extensions/`.
    * Enable **Developer mode** (toggle in the top right).
    * Click **Load unpacked**.
    * Select the `extension-chrome-study-timer` folder.

## 📖 How to Use
1.  Click the extension icon in your Chrome toolbar to open the **Study Timer**.
2.  Press **Start Timer** to begin your session.
3.  Add tasks to the list to track what you need to accomplish.
4.  Navigate to the **Options** page (right-click the extension icon > Options) to configure your profile.

