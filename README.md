# My CSS Practice Page (TuteDude Task 3)

## Project Description
A beginner-friendly HTML5 and CSS3  assignment demonstrating how CSS selectors and specificity work using an external stylesheet.

## Objective
To practice applying element, class, ID, and descendant selectors in external CSS without using inline styles, unnecessary classes/IDs, or external frameworks.

## Features
- Semantic HTML5 structure with UTF-8 encoding and responsive viewport meta tag.
- External stylesheet (`style.css`) linked in the `<head>` section.
- Three heading tags (`h1`, `h2`, `h3`) sharing the `.head` class, with `#bglime` overriding the second heading.
- Three `<p>` elements demonstrating the `p` element selector, `#para` ID selector, and `#para span` descendant selector.
- An unordered list (`<ul>`) with clickable links highlighting the word "here" using the `<mark>` element selector.
- An ordered list (`<ol>`) with five numbered items summarizing key CSS concepts.

## Technologies Used
- HTML5
- CSS3 (External Stylesheet)

## CSS Selectors Demonstrated
- **Element Selector (`body`, `main`, `p`, `mark`)**: Styles all matching HTML tags directly.
- **Class Selector (`.head`)**: Applies dark blue text to all three headings.
- **ID Selector (`#bglime`)**: Applies a light lime background and red text to the second heading, overriding `.head`.
- **ID Selector (`#para`)**: Changes the second paragraph's text colour to green.
- **Descendant Selector (`#para span`)**: Targets only the `<span>` inside `#para`, making the word "paragraph" black and larger.

## Folder Structure
```text
Task 3/
├── index.html
├── style.css
└── README.md
```

## How to Run the Project
1. Keep `index.html` and `style.css` in the same folder.
2. Open `index.html` in any web browser (such as Chrome, Edge, or Firefox).

## Learning Outcomes
- Linking an external CSS file to an HTML document.
- Understanding CSS specificity (ID selectors overriding class and element selectors).
- Using descendant selectors to style nested elements.
- Styling semantic tags like `<mark>` without adding extra IDs, classes, or inline CSS.

## Author
Samendra Bankar
