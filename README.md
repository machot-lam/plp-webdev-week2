# SpendWise - Personal Budget Tracker

SpendWise is a responsive web application designed to help users track their everyday income and expenses. This project is built using HTML5 and CSS3 as part of the Web Development Fundamentals course.

---

## 🚀 Features & What Was Built (Week 2 Updates)

In Week 2, several major features and structural upgrades were added to build upon the initial project layout:

### 1. Expense History Table (`index.html` & `style.css`)
- **Structure:** Built using standard HTML table elements (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, and `<td>`).
- **Data:** Pre-populated with 5 rows of hardcoded sample expense data covering different categories and dates.
- **Styling:** Styled using `border-collapse: collapse`, custom cell padding, a dark header background, alternating row background colors (`tr:nth-child(even)`), and a highlight on the first data row (`tr:first-child`).

### 2. Enhanced Add Expense Form
- **Form Wrapper:** Wrapped all form inputs in a semantic `<form>` element.
- **Category Selection:** Replaced the plain text input with a `<select>` dropdown menu offering 5 options: *Food*, *Transport*, *Rent*, *Entertainment*, and *Other*.
- **Submit Button:** Added an `<button type="button">` labeled "Add Expense" with `cursor: pointer` styling for a clickable hover effect.
- **Element IDs:** Assigned explicit `id` attributes (`expense-name`, `expense-amount`, `expense-category`, `expense-date`) to enable future JavaScript integration in Week 6.

### 3. Multimedia Integration
- **Logo Graphic:** Included an `<img>` tag next to the primary site heading with explicit `src`, `alt`, and `width` attributes.
- **Budgeting Video:** Embedded an educational budgeting YouTube video via an `<iframe>` tag configured with `width`, `height`, `title`, and `frameborder` attributes.

### 4. Interactive UI Components
- **Collapsible Instructions:** Utilized `<details>` and `<summary>` elements to create a toggleable "How to use this tracker" help guide.
- **Row Hover Effect:** Applied a CSS `:hover` state to table rows to visually highlight rows as the mouse moves over them.

---

## 🎨 Advanced CSS Selectors Used

To demonstrate modern CSS selection techniques, the stylesheet includes:

1. **Direct Child Selector (`.add-expense-section > h2`):** Targets only the heading directly inside the expense section for specific border underline styling.
2. **Descendant Selector (`.expenses-section td`):** Applies uniform font sizing to all table data cells within the expenses section.
3. **Position Pseudo-Classes (`tbody tr:nth-child(even)` & `tbody tr:first-child`):** Creates alternating background colors for improved table readability and highlights the top row.
4. **Negation Pseudo-Class (`input:not([type="button"])`):** Applies full-width inputs and border formatting to standard text/number/date fields while excluding buttons.
5. **Focus State (`input:focus, select:focus`):** Adds a high-contrast outline highlight when an input field is clicked or active.

---

## 📁 File Structure

```text
spendwise/
├── index.html   # Main HTML structure, table, form, and media elements
├── style.css    # Layout, colors, table formatting, and advanced selectors
└── README.md    # Project overview and documentation
