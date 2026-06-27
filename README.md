# 🧮 Web Calculator

A clean, responsive browser-based calculator built with HTML, CSS, and vanilla JavaScript. It supports common arithmetic operations through a familiar keypad-style interface and runs without external libraries, installation, or a backend server.

## 📖 Overview

Web Calculator provides a straightforward interface for performing everyday calculations. Users build an expression by selecting number and operator buttons, edit the current input, clear the display, and calculate the final result instantly.

The complete application is contained in a single HTML file, making it easy to study, share, and deploy as a static web page.

## ✨ Features

- 🔢 Enter digits from `0` to `9`
- ➕ Perform addition
- ➖ Perform subtraction
- ✖️ Perform multiplication
- ➗ Perform division
- 🔘 Add decimal values
- 🧹 Clear the entire expression with **AC**
- ⌫ Delete the most recent character with **DEL**
- 💯 Enter double zero with one button
- 🟰 Evaluate an expression instantly
- 📱 Display a centered, compact calculator interface
- 🚀 Run entirely in the browser without dependencies

## 🧰 Tech Stack

| Technology | Purpose |
| --- | --- |
| 🌐 HTML5 | Defines the display, keypad, buttons, and page structure |
| 🎨 CSS3 | Provides layout, colors, shadows, spacing, and visual states |
| ⚙️ JavaScript | Builds expressions, clears input, deletes characters, and calculates results |

## 🌟 Project Highlights

- **Single-file application:** Markup, styling, and behavior are contained in `calculator.html`.
- **Zero dependencies:** No frameworks, packages, or build tools are required.
- **Immediate feedback:** Every button press updates the display instantly.
- **Compact interface:** The keypad follows a familiar calculator layout.
- **Static deployment:** The application can be hosted on any static website service.
- **Beginner-friendly structure:** The direct relationship between controls and actions is easy to understand.

## 🏗️ System Architecture

The project uses a fully client-side architecture. Button interactions update the calculator display, while the browser's JavaScript engine processes the completed arithmetic expression.

```mermaid
flowchart LR
    U["👤 User"] --> UI["🧮 Calculator Keypad"]
    UI --> EH["⚙️ Button Event Handlers"]
    EH --> D["🖥️ Display Expression"]
    D --> E["🔢 Expression Evaluation"]
    E --> R["✅ Calculated Result"]
    R --> D
```

### 🧩 Main Components

| Component | Responsibility |
| --- | --- |
| 🖥️ Display field | Shows the current expression and final result |
| 🔢 Number buttons | Append numeric values to the expression |
| ➕ Operator buttons | Append arithmetic operators |
| 🧹 AC button | Clears the complete display |
| ⌫ DEL button | Removes the final character |
| 🟰 Equals button | Evaluates the current expression |

## 🔄 Application Workflow

```mermaid
flowchart TD
    A["🚀 Open calculator"] --> B["🔢 Select numbers and operators"]
    B --> C["🖥️ Update display expression"]
    C --> D{"🎯 Select an action"}
    D -- "AC" --> E["🧹 Clear display"]
    D -- "DEL" --> F["⌫ Remove final character"]
    D -- "More input" --> B
    D -- "Equals" --> G["⚙️ Evaluate expression"]
    G --> H["✅ Show result"]
    E --> B
    F --> B
    H --> B
```

### 🪜 Step-by-Step Flow

1. The user opens `calculator.html` in a browser.
2. Number and operator buttons append characters to the display.
3. **DEL** removes the most recently entered character.
4. **AC** clears the complete expression.
5. Selecting **=** evaluates the expression.
6. The calculated result replaces the expression in the display.

## 📁 Project Structure

```text
calculator/
├── calculator.html    # Application markup, styles, and calculator behavior
└── README.md           # Project documentation
```

## 🚀 Getting Started

### ✅ Prerequisites

A modern web browser such as Chrome, Edge, Firefox, or Safari is all that is required.

### 📥 Installation

1. Download or clone the project.
2. Locate `calculator.html`.
3. Open the file in your preferred web browser.

No package installation or build command is necessary.

### 🖥️ Optional Local Server

The project can also be served from its directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/calculator.html`.

## 🎯 Usage

1. Select number buttons to begin an expression.
2. Choose an arithmetic operator such as `+`, `-`, `*`, or `/`.
3. Enter the next number.
4. Select **=** to display the result.
5. Use **DEL** to correct the latest character or **AC** to start over.

### 🧪 Example Calculations

| Expression | Result |
| --- | ---: |
| `25 + 17` | `42` |
| `12 * 8` | `96` |
| `144 / 12` | `12` |
| `9.5 - 2.3` | `7.2` |

## 📸 Screenshots

### 🏠 Main Calculator Interface

![Web Calculator interface](calculator-app.png)

## 🎬 Demo Video

[▶️ Watch the Calculator App demonstration](calculator_demo.mp4)

## 🔐 Security and Technical Notes

- The current equals-button logic uses JavaScript's `eval()` function.
- Although the expression is assembled through calculator buttons, `eval()` is unsuitable for applications that accept unrestricted or untrusted text input.
- A custom expression parser is recommended for a more robust production implementation.
- The display field should be marked `readonly` to prevent arbitrary keyboard input.
- Invalid expressions and division by zero should receive clear error handling.

## ♿ Accessibility Considerations

- Add descriptive `aria-label` attributes to operator and action buttons.
- Associate the display with an accessible label.
- Provide visible keyboard focus styles.
- Support keyboard input for numbers, operators, Enter, Escape, and Backspace.
- Use semantic button elements instead of button-styled input controls in a future revision.

## 🔮 Future Improvements

- ⌨️ Add full keyboard support
- 🧠 Replace `eval()` with a safe expression parser
- ⚠️ Handle malformed expressions and division by zero
- 📜 Add calculation history
- 🌗 Provide light and dark themes
- 🔬 Add scientific calculator functions
- 💾 Preserve recent calculations with `localStorage`
- 📱 Improve spacing for very small mobile screens
- ♿ Strengthen accessibility and screen-reader support
- 🧪 Add automated tests for arithmetic operations

## 🙏 Acknowledgements

- Built with standard web technologies and browser APIs.
- Inspired by the familiar layout and interaction model of handheld calculators.
- Thanks to the web-development community for documentation and educational resources.

## 👨‍💻 Author

**Ravi Kumar Sharma**

Created as a frontend web-development project demonstrating interface design, event-driven interactions, and JavaScript arithmetic operations.

## 📄 License

This project is intended for educational and personal use. Add a `LICENSE` file before publishing or redistributing it under a specific open-source license.

