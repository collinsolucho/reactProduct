# React Product Checkpoint App

A modern, interactive React application built with React Router and React Bootstrap, featuring a beautiful product display with personalized greetings and dynamic styling.

## 🚀 Features

### Core Functionality

- **Product Display**: Showcases product information in an elegant card layout
- **Personalized Greeting**: Dynamic greeting system that displays user's name
- **Conditional Content**: Image display based on user input
- **Interactive Design**: Hover effects and smooth animations

### Technical Features

- **React Router**: Modern routing with file-based routing
- **React Bootstrap**: Professional UI components
- **Responsive Design**: Works seamlessly on all devices
- **Modern Styling**: Gradient backgrounds, glassmorphism effects, and animations

## 📁 Project Structure

```
my-react-router-app/
├── app/
│   ├── components/
│   │   ├── Name.jsx          # Product name component
│   │   ├── Price.jsx         # Product price component
│   │   ├── Description.jsx   # Product description component
│   │   ├── Image.jsx         # Product image component
│   │   └── index.js          # Component exports
│   ├── routes/
│   │   └── home.jsx          # Main home page component
│   ├── welcome/
│   │   └── welcome.jsx       # Welcome component
│   ├── product.js            # Product data (JSON object)
│   ├── routes.js             # React Router configuration
│   └── root.jsx              # Root component
├── public/
│   └── favicon.ico
├── package.json
├── vite.config.js
└── README.md
```

## 🛠️ Installation & Setup

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation Steps

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd my-react-router-app
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the port shown in terminal)

## 🎨 Customization

### Adding Your Name

Edit `app/routes/home.jsx` and modify line 7:

```javascript
const firstName = "YourName"; // Replace with your name
```

### Product Information

Edit `app/product.js` to change product details:

```javascript
export const product = {
  name: "Your Product Name",
  price: 99.99,
  description: "Your product description",
  imageUrl: "Your image URL",
};
```

### Styling

The app uses modern CSS features including:

- CSS Gradients
- Glassmorphism effects
- Smooth transitions
- Hover animations
- Responsive design

## 🧩 Components

### Product Components

- **Name**: Displays product name with enhanced typography
- **Price**: Shows price with gradient text effect
- **Description**: Renders product description with proper spacing
- **Image**: Displays product image with hover effects

### Layout Components

- **Card**: Bootstrap card with custom styling and animations
- **Container**: Responsive container with proper spacing
- **Greeting**: Personalized greeting with glassmorphism effect

## 🎯 Key Features

### Interactive Elements

- **Hover Effects**: Cards and images respond to mouse movement
- **Smooth Animations**: All transitions are smooth and professional
- **Conditional Rendering**: Content changes based on user input
- **Responsive Design**: Adapts to different screen sizes

### Visual Design

- **Gradient Background**: Beautiful purple-to-blue gradient
- **Glassmorphism**: Modern glass effect on greeting
- **Enhanced Shadows**: Multi-layered shadow effects
- **Typography**: Professional font hierarchy and spacing

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## 📦 Dependencies

### Core Dependencies

- `react`: ^18.0.0
- `react-dom`: ^18.0.0
- `react-router-dom`: ^6.0.0

### UI Dependencies

- `react-bootstrap`: ^2.0.0
- `bootstrap`: ^5.0.0

### Development Dependencies

- `@vitejs/plugin-react`: ^4.0.0
- `vite`: ^4.0.0

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- React Router for modern routing
- React Bootstrap for UI components
- Unsplash for beautiful images
- Vite for fast development experience

---

**Made with ❤️ using React, React Router, and React Bootstrap**
