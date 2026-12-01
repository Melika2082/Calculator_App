# Calculator App

A **calculator application** built with **Flutter** that evaluates full mathematical expressions â not just a single operation â using the `math_expressions` package.

## Overview

A clean, modern calculator that lets you type an entire expression (with parentheses and mixed operators) and computes the result in one step, respecting standard order of operations.

## Key Features

- â Standard arithmetic: addition, subtraction, multiplication and division
- ð§® **Full expression evaluation** (order of operations, parentheses) via `math_expressions`
- ð§¹ Clear (`AC`) and backspace controls
- ð Dark, modern UI with a custom color palette

## Technologies

- **Flutter / Dart**
- **math_expressions** â expression parser and evaluator
- **hexcolor** â color palette

## Getting Started

The Flutter project lives in the `calculator_application-main/` folder.

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/Calculator_App.git
cd Calculator_App/calculator_application-main
flutter pub get
flutter run
```

> **Note:** `pubspec.yaml` declares an `images/` asset folder that is not included in this repository.

## Project Structure

```
calculator_application-main/
âââ lib/
â   âââ constants.dart   # Color palette
â   âââ main.dart        # Calculator UI and evaluation logic
â   âââ ...
âââ pubspec.yaml
```
