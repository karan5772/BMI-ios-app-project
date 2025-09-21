# 📱 BMI Calculator iOS App

A modern iOS application that calculates Body Mass Index (BMI) with an intuitive user interface and provides personalized health advice based on the results.

## 🎯 Project Overview

This BMI Calculator is an iOS application built using Swift and UIKit that helps users calculate their Body Mass Index using interactive sliders for weight and height input. The app provides instant feedback with color-coded results and health recommendations.

## ✨ Features

- **Interactive UI**: Easy-to-use sliders for weight (kg) and height (cm) input
- **Real-time Updates**: Live display of selected values as you adjust the sliders
- **BMI Calculation**: Accurate BMI calculation using the standard formula: weight (kg) / height (m)²
- **Health Categories**: Color-coded results with personalized advice:
  - 🔵 **Underweight** (BMI < 18.5): Blue indicator
  - 🟢 **Healthy & Fit** (BMI 18.5-24.9): Green indicator
  - 🟡 **Overweight** (BMI 25.0-29.9): Yellow indicator
  - 🔴 **Obese** (BMI ≥ 30.0): Red indicator
- **Multi-screen Navigation**: Smooth transitions between calculation and results screens
- **Responsive Design**: Optimized for different iOS devices

## 🛠 Technical Implementation

### Architecture

- **Design Pattern**: Model-View-Controller (MVC)
- **Language**: Swift 5
- **Framework**: UIKit
- **Interface**: Storyboard with Auto Layout

### Project Structure

```
BMI Calculator/
├── Controller/
│   ├── BMIViewController.swift      # Main calculation screen
│   └── ResultViewController.swift   # Results display screen
├── Model/
│   ├── BMI.swift                   # BMI data model
│   └── CalculateBMI.swift          # BMI calculation logic
├── View/
│   └── Main.storyboard             # UI layout and constraints
└── Assets.xcassets/                # App icons and images
```

### Key Components

#### Models

- **`BMI`**: Struct containing BMI value, advice text, and color coding
- **`CalculateBMI`**: Handles BMI calculation logic and result categorization

#### Controllers

- **`BMIViewController`**: Manages input sliders and navigation to results
- **`ResultViewController`**: Displays calculated BMI with color-coded advice

## 📋 Requirements

- iOS 13.0+
- Xcode 12.0+
- Swift 5.0+

## 🚀 Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/karan5772/BMI-ios-app-project.git
   cd BMI-iOS
   ```

2. **Open in Xcode**

   ```bash
   open "BMI Calculator.xcodeproj"
   ```

3. **Build and Run**
   - Select your target simulator or device
   - Press `Cmd + R` to build and run the application

## 💡 How to Use

1. **Launch the app** and you'll see the main BMI calculation screen
2. **Adjust the weight slider** to set your weight in kilograms
3. **Adjust the height slider** to set your height in centimeters
4. **Tap "CALCULATE"** to compute your BMI
5. **View your results** with color-coded health advice
6. **Tap "RECALCULATE"** to return to the input screen

## 🎓 Learning Outcomes

This project demonstrates key iOS development concepts:

- **Multi-screen Navigation**: Using segues for screen transitions
- **Data Passing**: Transferring data between view controllers
- **MVC Architecture**: Separating concerns with proper design patterns
- **UI Components**: Working with sliders, labels, and buttons
- **Auto Layout**: Creating responsive designs for different screen sizes
- **Swift Fundamentals**: Structs, optionals, string formatting, and more
- **Color Management**: Using color literals and dynamic color coding
- **User Experience**: Creating intuitive and responsive interfaces

## 🔧 Customization

The app can be easily customized:

- **BMI Categories**: Modify ranges and advice in `CalculateBMI.swift`
- **UI Colors**: Update color literals for different health categories
- **Interface**: Adjust slider ranges, layouts, and styling in the storyboard
- **Animations**: Add custom transitions between screens

## 📱 Screenshots

_Add screenshots of your app here to showcase the UI_

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is available under the MIT License. See the LICENSE file for more info.

## 👨‍💻 Author

**Karan Choudhary**

- GitHub: [@karan5772](https://github.com/karan5772)

---

_Built with ❤️ using Swift and UIKit_
