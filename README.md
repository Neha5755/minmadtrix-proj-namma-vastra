
# Namma Vastra – Empowering Traditional Weavers Through Technology

## Overview

Namma Vastra is an Android application developed to support and promote traditional handloom weavers by providing a digital platform to showcase sarees, share weaver stories, explore trending designs, and estimate saree pricing. The application bridges the gap between artisans and modern customers using an easy-to-use mobile interface.

The project focuses on preserving cultural heritage while helping local weavers reach a wider audience through digital transformation.

---

# Project Objectives

* Promote traditional handloom sarees digitally
* Support local weavers and artisans
* Provide a platform to display saree collections
* Share authentic weaver stories and craftsmanship
* Help users estimate saree prices using smart calculations
* Improve visibility of traditional textile culture

---

# Features

## 1. Splash Screen

* Attractive startup screen
* Smooth navigation into the application
* Enhances user experience

## 2. Loom Gallery

* Displays different saree collections
* Shows saree details including:

  * Saree name
  * Description
  * Price
  * Weaver information
  * Color combinations
* Grid-based modern UI design

## 3. Upload Saree Feature

* Users can upload saree images
* Add saree details and descriptions
* Helps artisans digitally showcase products

## 4. Saree Detail Page

* Detailed product information
* Displays pricing and design details
* Contact option for customers

## 5. Weaver Story Section

* Highlights stories of traditional weavers
* Displays:

  * Weaver name
  * Experience
  * Village details
  * Specialty
  * Craft journey
* Encourages cultural awareness

## 6. Trend Board

* Displays trending saree colors and styles
* Seasonal fashion trends
* Modern UI with trend cards and color swatches

## 7. Price Calculator

* Calculates saree cost based on:

  * Yarn type
  * Design complexity
  * Saree length
  * Weaving time
* Helps provide transparent pricing

---

# Technologies Used

## Frontend

* Kotlin
* XML Layouts
* Android Studio
* Material Design Components

## Backend & Services

* Firebase Authentication
* Firebase Firestore
* Firebase Storage

## Libraries & Frameworks

* Android Jetpack Navigation
* RecyclerView
* ViewBinding
* Coil Image Loading Library
* Lifecycle Components

---

# Software Requirements

* Android Studio Hedgehog or above
* Gradle 8+
* Android SDK 34
* Kotlin Support
* Firebase Project Setup
* Internet Connection

---

# Hardware Requirements

## Minimum

* 4 GB RAM
* Intel i3 Processor
* Android Device / Emulator

## Recommended

* 8 GB RAM or higher
* Intel i5/i7 Processor
* Android 11 or above

---

# Project Structure

```
NammaVastra
│
├── app
│   ├── src/main
│   │   ├── java/com/nammaVastra/app
│   │   │   ├── adapter
│   │   │   ├── model
│   │   │   └── ui
│   │   ├── res
│   │   │   ├── layout
│   │   │   ├── drawable
│   │   │   ├── values
│   │   │   └── navigation
│   │   └── AndroidManifest.xml
│   │
│   └── build.gradle
│
├── gradle
├── settings.gradle
└── build.gradle
```

---

# Important Modules

## Models

* Saree.kt
* Trend.kt
* WeaverStory.kt

## Activities

* SplashActivity
* MainActivity
* UploadSareeActivity
* SareeDetailActivity

## Fragments

* LoomGalleryFragment
* WeaverStoryFragment
* TrendBoardFragment
* PriceCalculatorFragment

## Adapters

* SareeAdapter
* TrendAdapter
* ColorTrendAdapter
* WeaverStoryAdapter

---

# Firebase Integration

The application uses Firebase services for:

* User Authentication
* Cloud Firestore Database
* Image Storage
* Real-time data handling

Firebase configuration is added using:

* `google-services.json`
* Firebase BOM dependencies

---

# User Flow

1. User opens the application
2. Splash screen appears
3. Main dashboard opens
4. User can:

   * Browse sarees
   * View weaver stories
   * Explore trends
   * Calculate saree pricing
   * Upload saree collections
5. User interacts with detailed product pages

---

# Unique Features

## Cultural Preservation

The application digitally preserves traditional weaving culture and promotes regional handloom heritage.

## Weaver Empowerment

Provides visibility and digital opportunities for local artisans.

## Smart Pricing System

Price calculator helps estimate saree pricing fairly and transparently.

## Modern User Interface

Simple, attractive, and user-friendly Android UI.

## Trend Analysis

Fashion trend board helps users discover modern saree styles and seasonal color combinations.

---

# Advantages

* Easy to use
* Promotes traditional art
* Supports small-scale weavers
* Digital showcase platform
* Real-time accessibility
* Lightweight Android application

---

# Future Enhancements

* Online payment integration
* AI-based saree recommendations
* Live chat with weavers
* Multi-language support
* Order tracking system
* Admin dashboard
* E-commerce functionality
* AR saree preview

---

# Installation Steps

## Step 1: Clone Repository

```bash
git clone https://github.com/Neha5755/minmadtrix-proj-namma-vastra.git
```

## Step 2: Open in Android Studio

* Open Android Studio
* Select “Open Project”
* Choose the project folder

## Step 3: Sync Gradle

* Allow Gradle dependencies to download
* Wait for indexing to complete

## Step 4: Configure Firebase

* Add `google-services.json`
* Enable Firebase services

## Step 5: Run Application

* Connect Android device or emulator
* Click Run ▶

---

# GitHub Push Commands

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Add 64 files"

# Add remote repository
git remote add origin https://github.com/Neha5755/minmadtrix-proj-namma-vastra.git

# Rename branch to main
git branch -M main

# Push project to GitHub
git push -u origin main
```

---

# Challenges Faced

* Firebase configuration setup
* RecyclerView data handling
* UI responsiveness across devices
* Image upload management
* Navigation implementation

---

# Learning Outcomes

Through this project, the following concepts were learned:

* Android app development using Kotlin
* Firebase integration
* RecyclerView and adapters
* Navigation components
* UI/UX design principles
* Real-world problem solving
* Team collaboration and project management

---

# Conclusion

Namma Vastra is a socially impactful Android application designed to empower traditional handloom weavers through technology. The application combines cultural preservation with modern digital solutions by providing features such as saree galleries, trend exploration, pricing calculation, and weaver storytelling.

The project demonstrates how mobile technology can support local artisans, preserve heritage, and improve accessibility to traditional products in the digital era.

---

# Developer Information

## Project Name

Namma Vastra

## Developed Using

* Kotlin
* Android Studio
* Firebase
* XML

## Platform

Android

---

# License

This project is developed for educational and learning purposes.
