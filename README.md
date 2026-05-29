# JavaScript Calculator

A fully functional calculator built with vanilla JavaScript, featuring both mouse and keyboard support.

## Features

- **Basic Operations**: Addition (+), Subtraction (-), Multiplication (×), and Division (÷)
- **Decimal Support**: Handle decimal numbers with proper formatting
- **Keyboard Support**: Full keyboard input for numbers and operations
- **Number Formatting**: Displays large numbers with locale-aware formatting (e.g., 1,000,000)
- **Delete & Clear**: Remove last digit or clear entire calculation

## Usage

### Mouse/Touch
- Click number buttons (0-9) and decimal point (.) to input values
- Click operator buttons (+, -, ×, ÷) to perform operations
- Click `=` or press Enter to calculate the result
- Click `C` or press Escape to clear
- Click `⌫` or press Backspace to delete the last digit

### Keyboard Shortcuts
| Key | Action |
|-----|--------|
| 0-9 | Input numbers |
| . | Add decimal point |
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| Enter or = | Calculate result |
| Backspace | Delete last digit |
| Escape | Clear all |

## Project Structure

```
├── script.js      # Calculator logic and event handlers
├── index.html     # HTML structure (required)
├── styles.css     # Styles (required)
└── README.md      # This file
```

## Required HTML Elements

The script expects the following HTML elements with these CSS classes:

- `.previous-operand` - Displays the previous operand and current operation
- `.current-operand` - Displays the current input/result
- `.number-btn` - Number buttons (with `data-number` attribute)
- `.operator-btn` - Operator buttons (with `data-operator` attribute)
- `.clear-btn` - Clear button
- `.delete-btn` - Delete button
- `.equals-btn` - Equals button

## How It Works

The calculator uses a `Calculator` class that manages:
- Current and previous operands
- The selected operation
- Display updates with number formatting
- Computation logic for all operations

## Browser Support

Works in all modern browsers that support ES6+ JavaScript features.

## License

MIT
