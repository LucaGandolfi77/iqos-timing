# 🚬 IQOS Timer App

A modern, mobile-optimized web application that helps users manage their IQOS smoking schedule with intelligent timing and comprehensive tracking features.

## ✨ Features

- **⏰ Smart Timer System**: Automatically calculates 20 daily smoking slots from 8:00 AM to midnight (48-minute intervals)
- **📊 Real-time Statistics**: Track daily consumption, remaining slots, and current position
- **📱 Mobile-First Design**: Optimized for iPhone with modern glassmorphism UI
- **📈 Progress Tracking**: Visual countdown timer with progress bar
- **📋 Session History**: Complete log of today's smoking sessions
- **🎯 Visual Schedule Grid**: Color-coded overview of all scheduled times
- **💾 Data Persistence**: Automatic saving using browser localStorage
- **🔄 Live Updates**: Real-time countdown and status updates

## 🚀 Demo

The application runs entirely in the browser with no server requirements. Simply open the HTML file in any modern web browser.

## 📱 Screenshots

The app features a beautiful gradient background with glassmorphism effects, including:
- Large countdown timer display
- One-tap "I just smoked" button
- Statistics dashboard
- Complete schedule overview
- Detailed session history

## 🛠️ Installation

### Method 1: Direct Download
1. Download the `iqos-timer.html` file
2. Open it in any modern web browser
3. For mobile use, add to home screen for app-like experience

### Method 2: Local Development
```bash
# Clone or download the file
# No build process required - it's a single HTML file
# Open directly in browser
open iqos-timer.html
```

## 📖 Usage

### Getting Started
1. Open the application in your browser
2. The app automatically generates 20 time slots from 8:00 AM to midnight
3. Each slot is spaced 48 minutes apart (perfect for one pack per day)

### Core Functions
- **Next IQOS Timer**: Shows when your next smoking session should be
- **Mark Consumption**: Tap "✓ Ho fumato ora" when you smoke
- **Track Progress**: Monitor daily consumption and remaining slots
- **View Schedule**: See all 20 scheduled times with completion status
- **Review History**: Check your smoking log for the day

### Visual Indicators
- 🟡 **Yellow**: Current/upcoming time slot
- 🟢 **Green**: Completed time slot
- ⚪ **White**: Future time slot

## ⚙️ Configuration

The app uses these default settings (modifiable in the JavaScript section):

```javascript
const DAILY_TOTAL = 20;        // Total IQOS per day
const START_HOUR = 8;          // Start time (8:00 AM)
const END_HOUR = 24;           // End time (midnight)
const INTERVAL_MINUTES = 48;   // Minutes between sessions
```

## 🏗️ Technical Details

### Built With
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with glassmorphism effects
- **Vanilla JavaScript**: No external dependencies
- **Local Storage API**: Data persistence

### Browser Support
- ✅ Safari (iOS/macOS)
- ✅ Chrome (Android/Desktop)
- ✅ Firefox
- ✅ Edge

### Key Features
- **Responsive Design**: Adapts to all screen sizes
- **PWA-Ready**: Can be installed as a web app
- **Offline Capable**: Works without internet connection
- **Touch Optimized**: Gesture-friendly interface

## 📊 Algorithm

The scheduling algorithm distributes 20 IQOS sessions evenly across 16 hours (8:00 AM - 12:00 AM):

```
Total time: 16 hours = 960 minutes
Interval: 960 ÷ 20 = 48 minutes
Schedule: 8:00, 8:48, 9:36, 10:24, 11:12, ...
```

## 🔧 Customization

### Changing the Schedule
Modify the configuration constants at the top of the JavaScript section:

```javascript
// Example: 15 sessions from 9 AM to 9 PM
const DAILY_TOTAL = 15;
const START_HOUR = 9;
const END_HOUR = 21;
const INTERVAL_MINUTES = (21-9) * 60 / 15; // Auto-calculate interval
```

### Styling
The CSS uses CSS custom properties for easy theme customization:

```css
:root {
  --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --accent-color: #FFD700;
  --glass-bg: rgba(255, 255, 255, 0.1);
}
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines
- Maintain mobile-first approach
- Keep the single-file architecture
- Test on multiple devices/browsers
- Follow existing code style
- Add comments for complex logic

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This application is a personal timing tool and should not be considered medical advice. Users should consult healthcare professionals regarding smoking cessation or health-related concerns.

## 🐛 Bug Reports

Found a bug? Please open an issue with:
- Device/browser information
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

## 💡 Feature Requests

Have an idea? We'd love to hear it! Open an issue with the `enhancement` label.

## 📞 Support

- Create an issue for bug reports or questions
- Check existing issues before creating new ones
- Provide detailed information for faster resolution

## 🏷️ Version History

- **v1.0.0** - Initial release with core timing and tracking features

---

<p align="center">Made with ❤️ for better IQOS timing management</p>
<p align="center">⭐ Star this repo if you find it helpful!</p>