# JSON Parser

A fast, zero-dependency JSON viewer that runs directly in the browser.

This app lets you paste or type JSON, validate it instantly, and explore it as a collapsible tree with rich visual feedback.

## 🌐 Live Demo

Try it here: https://ananduprasad.github.io/json-parser/

## ✨ Highlights

- Syntax-highlighted tree view for keys, strings, numbers, booleans, and null values
- Automatic live validation with a parse error message when input is invalid
- Collapsible object and array nodes for easy navigation
- Expand and collapse controls for the full tree
- Search and highlight support for matching keys or values
- Full path previews for nodes using dot notation
- One-click copy actions for entire JSON or individual values
- Live stats such as total keys, depth, object count, array count, and input size
- Line numbers for both the editor and parsed tree
- Resizable split-pane layout for editing and inspection side by side
- Sample data button for instant testing

## 🚀 Usage

Open `index.html` in any modern browser. No server setup or build step is required.

You can also use the live demo link above to try the app immediately.

## 📁 Project Structure

```text
json-parser/
├── index.html   # App layout and UI markup
├── styles.css   # Visual styling and layout rules
├── app.js       # Parsing, rendering, and interaction logic
└── README.md    # Project documentation
```

## ⌨️ Quick Reference

| Action | How to do it |
|---|---|
| Parse JSON | Click the **▶ Parse** button or wait about 600 ms after typing |
| Hide or restore the input pane | After a successful parse, click **Hide Input** to give the tree more room. Click **Show Input** to edit again. |
| Load sample data | Click **⚡ Sample** |
| Clear input | Click **✕ Clear** |
| Toggle line numbers | Click **# Lines** |
| Collapse a node | Click the **▸** arrow on an object or array |
| Expand a node | Click the **▾** arrow |
| Expand all nodes | Click **⊞ Expand All** |
| Collapse to the first level | Click **⊟ Collapse All** to keep top-level keys or array items visible |
| Copy the full JSON | Click **⎘ Copy JSON** |
| Copy a single value | Hover a node and click the copy action |
| Search the tree | Type in the search box in the tree panel |
| Resize the panels | Drag the vertical divider |

## 💡 Notes

The app is intentionally lightweight and dependency-free, making it easy to run locally or share as a simple static page.