Add assets

Place the worker icon image inside assets/Img/w.png.

Update your pubspec.yaml to include:

flutter:
  assets:
    - assets/Img/w.png


Run the app

flutter run

🛠️ Project Structure
lib/
│
├── main.dart          # Entry point of the app
│
└── view/
    ├── Login.dart     # Login screen
    ├── Home.dart      # Home screen with manual check-in button
    └── checking_Popup.dart # Popup dialog for check-in

💡 Approach

UI Theme: Dark mode with orange highlights for better readability and modern styling.

Navigation:

App starts at LoginPage.

Navigates to HomePage after login.

HomePage includes a drawer, bottom navigation bar, and working hours section.

Manual Check-in:

Triggered via a button on the home screen.

Opens a custom popup dialog (CheckInDialog).

Popup Dialog Features:

Worker type display with an icon.

Dropdowns for Project and Gate selection.

Radio buttons for Work Type (Budget/Issue).

Confirming check-in closes the dialog and shows a SnackBar.

✅ Example Flow

User logs in → redirected to Home.

Home screen shows working hours + "Manual Check-in" button.

Clicking the button → opens a Check-in dialog.

User selects project, gate, and work type → confirms.

Success message is displayed via SnackBar.

📌 Tech Stack

Flutter (Dart)

Material Design Widgets

State management handled locally with setState.
