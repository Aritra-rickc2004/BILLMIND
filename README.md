# BillMind - Simple Bill Reminder App

BillMind is a modern, user-friendly mobile application designed to help users track their personal financial obligations and never miss a bill payment again. Built with Flutter, it provides an intuitive interface for managing bills with features like reminders, categorization, and recurring bill support.

## 🎯 Features

### Core Functionality
- **Add New Bills**: Easily add bills with name, amount, due date, and category
- **Bill Management**: View, edit, and delete bills
- **Payment Tracking**: Mark bills as paid/unpaid with a simple toggle
- **Smart Categorization**: Organize bills by categories (Utilities, Rent, Subscriptions, etc.)
- **Due Date Alerts**: Get notifications before bills are due
- **Recurring Bills**: Automatically create next month's bill when current one is paid

### User Experience
- **Modern UI**: Clean, intuitive design with Material Design 3
- **Dashboard**: Overview of upcoming and paid bills
- **Statistics**: Quick view of total unpaid amounts and overdue bills
- **Search**: Find bills quickly by name or category
- **Offline First**: Works completely offline - no internet required
- **Privacy**: All data stored locally on your device

## 🛠️ Technology Stack

- **Framework**: Flutter 3.0+
- **Language**: Dart
- **Database**: SQLite (local storage)
- **State Management**: Provider
- **Notifications**: flutter_local_notifications
- **UI**: Material Design 3 with custom theming

## 📱 Screenshots

The app features:
- **Home Screen**: Dashboard with tabs for upcoming and paid bills
- **Add/Edit Screen**: Form for creating and modifying bills
- **Bill Cards**: Beautiful cards showing bill details and status
- **Statistics**: Visual overview of your financial obligations

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Android Studio / VS Code
- Android device or emulator (API level 21+)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd billmind
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Building for Production

**Android APK:**
```bash
flutter build apk --release
```

**Android App Bundle:**
```bash
flutter build appbundle --release
```

## 📁 Project Structure

```
lib/
├── main.dart                 # App entry point
├── models/
│   └── bill.dart            # Bill data model
├── providers/
│   └── bill_provider.dart   # State management
├── screens/
│   ├── home_screen.dart     # Main dashboard
│   └── add_bill_screen.dart # Add/edit bills
├── services/
│   ├── database_service.dart    # SQLite operations
│   └── notification_service.dart # Local notifications
└── widgets/
    ├── bill_card.dart       # Bill display card
    ├── statistics_card.dart # Statistics display
    └── empty_state.dart     # Empty state widget
```

## 🔧 Configuration

### Database
The app uses SQLite for local storage. The database is automatically created when the app first runs.

### Notifications
Local notifications are scheduled for bill reminders:
- 7 days before due date
- 3 days before due date  
- 1 day before due date

### Permissions
The app requires these Android permissions:
- `VIBRATE`: For notification vibrations
- `RECEIVE_BOOT_COMPLETED`: To restore notifications after device restart
- `SCHEDULE_EXACT_ALARM`: For precise reminder scheduling

## 📊 Data Model

### Bill Entity
```dart
class Bill {
  int? id;           // Database primary key
  String name;        // Bill name
  double amount;      // Amount due
  DateTime dueDate;   // Due date
  String category;    // Bill category
  bool isPaid;        // Payment status
  bool isRecurring;   // Recurring bill flag
  DateTime? paidDate; // When bill was paid
  DateTime createdAt; // Creation timestamp
}
```

## 🎨 Customization

### Themes
The app uses a custom Material 3 theme with:
- Primary color: Blue (#2196F3)
- Custom typography with Poppins font
- Rounded corners and subtle shadows
- Consistent spacing and padding

### Categories
Predefined bill categories can be modified in `add_bill_screen.dart`:
- Utilities
- Rent
- Insurance
- Subscriptions
- Phone & Internet
- Transportation
- Entertainment
- Healthcare
- Education
- Other

## 🧪 Testing

The app includes comprehensive testing:
- **Unit Tests**: For models and services
- **Widget Tests**: For UI components
- **Integration Tests**: For complete user flows

Run tests with:
```bash
flutter test
```

## 📱 Platform Support

- **Android**: Full support (API 21+)
- **iOS**: Basic support (not fully tested)
- **Web**: Not supported in current version
- **Desktop**: Not supported in current version

## 🔒 Privacy & Security

- **Local Storage**: All data stored on device only
- **No Cloud Sync**: No data transmitted to external servers
- **Offline Operation**: App works without internet connection
- **Data Ownership**: Users have complete control over their data

## 🚧 Known Limitations

- Single user per device
- No cloud backup
- No data export/import
- English language only
- No multi-currency support

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Team

- **Kaustav Saha** - Team Lead, Backend Developer
- **Aritra Chowdhury** - Frontend Developer

## 🙏 Acknowledgments

- **Prof. Subhabrata Sengupta** - Project Mentor
- **Prof. Dr. Rupayan Das** - Project Mentor
- Flutter and Dart communities
- Open source contributors

## 📞 Support

For support or questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**BillMind** - Never miss a bill again! 💰📱
