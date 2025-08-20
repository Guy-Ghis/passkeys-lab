# 🔐 Passkeys Demo

A modern, beautifully designed React application demonstrating WebAuthn passkey technology. This comprehensive demo showcases real-world use cases for passwordless authentication with a polished, production-ready UI/UX.

## ✨ Features

### 🎨 Modern Design
- **Glassmorphism UI**: Beautiful gradient backgrounds with semi-transparent cards
- **Responsive Design**: Mobile-first approach with seamless device adaptation
- **Interactive Elements**: Smooth animations and hover effects
- **Accessibility**: WCAG compliant with full keyboard navigation support

### 🔒 Three Demo Scenarios

1. **🏠 Core Passkey Implementation**
   - Simple registration and authentication flow
   - Comprehensive error handling and user feedback
   - Step-by-step guidance for new users

2. **🏦 Banking Use Case**
   - Mock banking interface with account balance
   - Step-up authentication for high-value transactions (>€150)
   - Quick test buttons for various transaction amounts
   - Smart validation with balance checking

3. **🚀 Startup Use Case**
   - A/B testing between password and passkey signup flows
   - Performance timing measurements
   - Conversion tracking to newsletter subscription
   - Flow reset functionality for testing different paths

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- Modern browser with WebAuthn support
- Device with biometric authentication or security key

### Installation & Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the backend server:**
   ```bash
   node server.js
   ```
   Backend will run on `http://localhost:3001`

3. **Start the frontend (in a new terminal):**
   ```bash
   npm start
   ```
   Frontend will open automatically at `http://localhost:3000`

### 🎯 First Time Setup
1. Navigate to the Home page
2. Register a new user with a unique username
3. Complete the passkey registration on your device
4. Test authentication by logging in
5. Explore the Banking and Startup demos

> **Note**: WebAuthn requires HTTPS or localhost for security. The demo works perfectly on localhost during development.

## 📖 Using the Demos

### 🏠 Core Passkey Implementation
- **Purpose**: Demonstrate basic passkey registration and authentication
- **Flow**: Enter username → Register passkey → Login with passkey
- **Features**: Input validation, loading states, comprehensive error handling

### 🏦 Banking Demo
- **Purpose**: Showcase step-up authentication for sensitive operations
- **Flow**: Enter transaction amount → Automatic or step-up authentication based on amount
- **Key Thresholds**: 
  - ≤€150: Instant processing
  - >€150: Requires passkey authentication
- **Features**: Account balance display, quick test buttons, transaction validation

### 🚀 Startup Demo
- **Purpose**: A/B test comparison between password and passkey flows
- **Flow**: Random assignment → Complete signup → Newsletter subscription
- **Metrics**: Registration time tracking, conversion rate measurement
- **Features**: Flow reset, performance comparison, test result dashboard

## 🧪 Testing & Quality

### Comprehensive Testing
- **Manual Testing**: Detailed testing guide with scenarios
- **Browser Compatibility**: Chrome, Firefox, Safari, Edge support
- **Device Testing**: Desktop, mobile, and tablet compatibility
- **Error Scenarios**: Graceful handling of edge cases

### Test the Application
```bash
npm test
```

For detailed testing scenarios, see [`TESTING_GUIDE.md`](./TESTING_GUIDE.md)

## 🎨 Design Features

### Visual Improvements
- **Modern Gradient Background**: Purple-to-blue gradient design
- **Glassmorphism Cards**: Semi-transparent cards with backdrop blur
- **Consistent Color System**: Semantic color coding for different message types
- **Smooth Animations**: Hover effects and loading state transitions

### User Experience
- **Responsive Navigation**: Mobile-friendly navigation with icons
- **Loading Indicators**: Clear feedback during async operations
- **Error Handling**: User-friendly error messages with recovery guidance
- **Success Celebrations**: Engaging success messages with visual feedback

## 🔧 Browser Compatibility

### Supported Browsers
- ✅ Chrome/Chromium 67+
- ✅ Firefox 60+
- ✅ Safari 14+
- ✅ Edge 79+

### WebAuthn Features
- 🔐 Platform authenticators (Touch ID, Face ID, Windows Hello)
- 🔑 External authenticators (USB security keys, Bluetooth)
- 📱 Mobile biometric authentication
- 💻 Desktop biometric authentication

## 📚 Documentation

- [`TESTING_GUIDE.md`](./TESTING_GUIDE.md) - Comprehensive testing scenarios and manual test cases
- [`IMPROVEMENTS.md`](./IMPROVEMENTS.md) - Detailed summary of all enhancements and improvements made to the application

## 🛠️ Technical Stack

- **Frontend**: React 19, React Router, Modern CSS
- **Backend**: Express.js, Node.js
- **WebAuthn**: SimpleWebAuthn library
- **Styling**: Custom CSS with glassmorphism and gradient design
- **Testing**: React Testing Library, Jest

## 🔒 Security Considerations

This is a **demonstration application** designed for learning and testing. For production use, consider:
- HTTPS enforcement
- Rate limiting and abuse protection
- Persistent credential storage
- Enhanced error logging and monitoring
- Additional input validation and sanitization

## 🤝 Contributing

Feel free to explore, test, and provide feedback on the implementation. This demo serves as a foundation for understanding WebAuthn integration with modern web applications.

## 📄 License

This project is for educational and demonstration purposes.# passkeys-lab
