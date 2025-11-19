
# Project Blueprint

## Overview

This project is a Flutter application that aims to replicate a user interface similar to Blinkit, showcasing a grid of products. It will feature a modern, clean design with a focus on good user experience, theming, and responsive layout.

## Style, Design, and Features

### Initial Version

*   **UI:** A grid-based layout displaying product cards.
*   **Theming:**
    *   Uses Material 3 with `ColorScheme.fromSeed`.
    *   Custom typography with `google_fonts`.
    *   Support for both light and dark themes.
    *   A theme toggle switch in the `AppBar`.
*   **Widgets:**
    *   `ProductCard`: A custom widget to display product information (image, name, description, price).
    *   `GridView`: To arrange the product cards in a responsive grid.
*   **State Management:** `provider` is used for managing the application's theme.

## Current Plan

*   **Goal:** Create the initial UI for the Blinkit-style product display.
*   **Steps:**
    1.  Add `google_fonts` and `provider` to the `pubspec.yaml`.
    2.  Create a `Product` model to represent item data.
    3.  Create a list of mock product data.
    4.  Implement the `ProductCard` widget for displaying items.
    5.  Set up the main application structure with `ChangeNotifierProvider` for theme management.
    6.  Define the light and dark themes using `ThemeData` and `google_fonts`.
    7.  Build the home page with an `AppBar` and a `GridView` of `ProductCard`s.
    8.  Add a theme toggling button to the `AppBar`.
