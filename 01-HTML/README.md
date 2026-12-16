# HTML

HTML stands for HyperText Markup Language.

HTML is the standard markup language used to create and structure web pages. It tells the browser how to display content such as headings, paragraphs, images, links, tables, and forms.

## Website?

A website is a collection of web pages stored on a **server** (a computer that is always online) and opened by users through a **browser**.

- Every website has an address called a **URL** (e.g. `https://example.com`).
- A **domain name** is the human-friendly name (`example.com`). It maps to an **IP address** through DNS.
- Websites are built mainly with three technologies:

| Technology | Purpose |
|------------|---------|
| HTML | Structure and content |
| CSS | Style and layout |
| JavaScript | Behavior and interactivity |

**How a page loads:**

1. You type a URL in the browser.
2. The browser sends a **request** to the server.
3. The server sends back a **response** (HTML, CSS, JS, images).
4. The browser reads these files and displays the page.

**Static vs dynamic:** 

- A static site shows the same content to everyone.
- A dynamic site changes content based on the user or data (e.g. social media feeds).

## Browser basics

A **browser** is software that requests, reads and displays web pages. 

Examples: Chrome, Firefox, Safari, Edge.

Main parts of a browser:

- **Address bar**: where you type the URL.
- **Tabs**: open multiple pages at once.
- **Back / Forward / Refresh buttons**: navigate and reload.
- **Bookmarks**: saved pages.
- **Rendering engine**: converts HTML/CSS into what you see (Blink in Chrome, Gecko in Firefox, WebKit in Safari).
- **JavaScript engine**: runs JS code (V8 in Chrome).

## Developer Tools

DevTools are built into the browser and help you inspect and debug a page.

**Open them with:** `F12`, or `Ctrl + Shift + I` (Windows/Linux) or right-click → **Inspect**.

| Tab | What it does |
|-----|--------------|
| Elements | View and edit HTML and CSS live |
| Console | See errors, run JavaScript, use `console.log()` |
| Sources | View and debug JS files |
| Network | See every file the page loads and how long it takes |
| Application | Inspect cookies, localStorage, etc. |

Edits made in DevTools are temporary. They disappear when you refresh the page.

## HTML document structure

**HTML** (HyperText Markup Language) describes the structure of a web page using **tags**.

A tag usually has an opening and closing part: `<p>Hello</p>`. Some tags are self-closing, like `<img>` and `<br>`.

## HTML Attributes

An attribute is extra information added to an HTML tag, written as a name and value like `href="https://example.com"`, that changes how the element behaves or looks.

### Syntax

Attributes go inside the **opening tag**, as `name="value"`.

```html
<a href="https://www.google.com">Google</a>
```

Here `href` is the attribute name and `"https://www.google.com"` is its value.

### Rules

- Always written in the opening tag, never in the closing tag.
- Written as `name="value"`, with the value in quotes.
- An element can have more than one attribute, separated by spaces.
- Names are not case-sensitive, but lowercase is the standard.

```html
<img src="cat.jpg" alt="A cat" width="300" height="200">
```

### Common attributes

| Attribute | Used with | Purpose |
|-----------|-----------|---------|
| `href` | `<a>` | Link destination |
| `src` | `<img>`, `<script>` | Path of the file to load |
| `alt` | `<img>` | Text shown if the image fails to load |
| `width` / `height` | `<img>`, `<table>` | Size of the element |
| `title` | Any element | Tooltip text shown on hover |
| `style` | Any element | Inline CSS styling |
| `target` | `<a>` | Where to open the link (`_blank` = new tab) |
| `lang` | `<html>` | Language of the page |

### Global attributes

These work on almost every HTML element.

| Attribute | Purpose |
|-----------|---------|
| `id` | Unique name for one element |
| `class` | Group name, can be shared by many elements |
| `style` | Inline CSS |
| `title` | Tooltip text |
| `hidden` | Hides the element |
| `data-*` | Stores custom data |

```html
<p id="intro" class="text" style="color: blue;" title="Intro paragraph">Hello</p>
```

### `id` vs `class`

| `id` | `class` |
|------|---------|
| Must be unique on the page | Can be used on many elements |
| One id per element | An element can have several classes |
| Used in CSS as `#name` | Used in CSS as `.name` |

### Boolean attributes

Some attributes have no value. If they are present, they are "on".

```html
<input type="text" required disabled>
<button disabled>Can't click</button>
```

Examples: `required`, `disabled`, `readonly`, `checked`, `hidden`.

## HTML Comments

A comment is a note written inside HTML code. The browser ignores it, so it is not shown on the page. Comments help explain code, organize sections, and temporarily hide code.

### Syntax

```html
<!-- This is a comment -->
```

A comment starts with `<!--` and ends with `-->`.

### Single-line comment

```html
<!-- Main heading of the page -->
<h1>Welcome</h1>
```

### Multi-line comment

```html
<!--
  This is a comment
  that spans multiple lines.
-->
<p>Hello, World!</p>
```

### Hiding code temporarily

Wrapping code in a comment stops the browser from displaying it, without deleting it.

```html
<p>This paragraph is visible.</p>
<!-- <p>This paragraph is hidden.</p> -->
```

### Marking sections

```html
<!-- Header section -->
<header>...</header>

<!-- Footer section -->
<footer>...</footer>
```

### Basic template

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
  </body>
</html>
```

### `<!DOCTYPE html>`
Tells the browser this is an HTML5 document.

### `<html>`
The root element. Everything goes inside it. The `lang` attribute sets the page language.

### `<head>`
Holds information **about** the page. Nothing here is shown on the page itself (except the title in the tab).

Common content:
- `<title>`: text shown in the browser tab
- `<meta>`: character set, viewport, description
- `<link>`: connects CSS files
- `<script>`: connects JS files

### `<body>`
Holds everything **visible** on the page: text, images, links, forms, etc.

## Headings

HTML has six heading levels, from `<h1>` (most important) to `<h6>` (least important).

```html
<h1>Main Title</h1>
<h2>Section Title</h2>
<h3>Sub-section</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

**Tips:**
- Use only one `<h1>` per page.
- Don't skip levels (go `h1` → `h2` → `h3`).
- Choose headings for meaning, not for size. Use CSS to change size.
- Headings help SEO and screen readers.

## Paragraphs

The `<p>` tag defines a paragraph. Browsers add space above and below it.

```html
<p>This is a paragraph of text.</p>
<p>This is another paragraph.</p>
```

## Formatting Elements

Formatting elements are HTML tags that change how text looks or give it extra meaning, such as bold, italic or highlighted.

| Tag | Purpose |
|-----|---------|
| `<b>` | Bold text (no extra importance) |
| `<strong>` | Important text |
| `<i>` | Italic text (no extra emphasis) |
| `<em>` | Emphasized text |
| `<u>` | Underlined text |
| `<mark>` | Highlighted text |
| `<small>` | Smaller text |
| `<del>` | Deleted (strikethrough) text |
| `<ins>` | Inserted (underlined) text |
| `<sub>` | Subscript |
| `<sup>` | Superscript |

### Example

```html
<p>This is <b>bold</b> and this is <strong>important</strong>.</p>
<p>This is <i>italic</i> and this is <em>emphasized</em>.</p>
<p>This is <mark>highlighted</mark> text.</p>
<p>Price: <del>$100</del> <ins>$80</ins></p>
<p>Water is H<sub>2</sub>O and 2<sup>3</sup> = 8.</p>
```

### `<b>` vs `<strong>`, `<i>` vs `<em>`

- `<b>` and `<i>` only change the **look**.
- `<strong>` and `<em>` also add **meaning**, so screen readers and search engines treat the text as important or emphasized.
- Prefer `<strong>` and `<em>` when the text really matters.

- Formatting tags style text or add meaning to it.
- They are inline elements, so they stay inside the line of text.
- For heavy styling, use CSS instead of formatting tags.

## HTML Quotation and Citation

These elements mark quoted text, abbreviations, contact details and the title of a work, so the browser and screen readers understand what each part means.

| Tag | Purpose |
|-----|---------|
| `<blockquote>` | Long quotation (block, indented by default) |
| `<q>` | Short inline quotation (browser adds quote marks) |
| `<abbr>` | Abbreviation or acronym |
| `<address>` | Contact information for the author or owner |
| `<cite>` | Title of a creative work (book, movie, song, etc.) |
| `<bdo>` | Overrides the text direction |

### `<blockquote>`

Used for a longer quote taken from another source. The `cite` attribute holds the source URL (not shown on the page).

```html
<blockquote cite="https://www.example.com/source">
  The only way to learn programming is by writing code.
</blockquote>
```

### `<q>`

Used for a short quote inside a sentence. The browser adds the quotation marks automatically.

```html
<p>She said, <q>HTML is easy to learn.</q></p>
```

### `<abbr>`

Marks an abbreviation. The `title` attribute shows the full form when you hover over it.

```html
<p><abbr title="HyperText Markup Language">HTML</abbr> is the structure of a web page.</p>
```

### `<address>`

Defines contact information. Browsers show it in italics.

```html
<address>
  Written by Asha.<br>
  Email: <a href="mailto:asha@example.com">asha@example.com</a><br>
  Thrissur, Kerala
</address>
```

### `<cite>`

Marks the title of a work, such as a book, movie or article. It is shown in italics.

```html
<p><cite>The Alchemist</cite> is a popular novel.</p>
```

### `<bdo>`

"Bi-directional override" reverses the text direction using `dir="rtl"` (right to left) or `dir="ltr"`.

```html
<bdo dir="rtl">Hello World</bdo>
```

Output: `dlroW olleH`

## Links

The anchor tag `<a>` creates a link. The `href` attribute holds the destination.

```html
<a href="https://www.google.com">Go to Google</a>
```

**Open in a new tab:**

```html
<a href="https://www.google.com" target="_blank" rel="noopener noreferrer">Google</a>
```

**Types of links:**

```html
<!-- External link -->
<a href="https://github.com">GitHub</a>

<!-- Internal link (another file in your project) -->
<a href="about.html">About Us</a>

<!-- Link to a section on the same page -->
<a href="#contact">Jump to Contact</a>
<h2 id="contact">Contact</h2>

<!-- Email link -->
<a href="mailto:name@example.com">Send email</a>

<!-- Phone link -->
<a href="tel:+911234567890">Call us</a>
```

## Images

The `<img>` tag displays an image. It is self-closing.

```html
<img src="images/cat.jpg" alt="A cat sitting on a sofa" width="300" height="200" />
```

| Attribute | Meaning |
|-----------|---------|
| `src` | Path or URL of the image |
| `alt` | Text shown if the image fails to load; read by screen readers |
| `width` / `height` | Size in pixels |

**Image as a link:**

```html
<a href="https://example.com">
  <img src="logo.png" alt="Company logo" />
</a>
```

**Paths:**
- `logo.png`: same folder
- `images/logo.png`: inside the `images` folder
- `../logo.png`: one folder up

Always write a meaningful `alt` text.

## Lists

- HTML lists allow web developers to group a set of related items in lists.
- There are three main types of lists in HTML:
  
  1. Unordered lists (`<ul>`)
  2. Ordered lists (`<ol>`)
  3. Description lists (`<dl>`)

### Unordered list (bullets)

- An unordered list starts with the `<ul>` tag. Each list item starts with the `<li>` tag.
- The list items will be marked with bullets (small black circles) by default

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

### Ordered list (numbers)

- An ordered list starts with the `<ol>` tag. Each list item starts with the `<li>` tag.
- The list items will be marked with numbers by default.

```html
<ol>
  <li>Open the editor</li>
  <li>Write code</li>
  <li>Save the file</li>
</ol>
```

Useful attributes: `<ol type="A">` (letters) and `<ol start="5">` (start at 5).

### Description list

- A description list defines terms, and a description of each term.
- The `<dl>` tag defines the description list, the `<dt>` tag defines the term (name), and the `<dd>` tag describes each term

```html
<dl>
  <dt>HTML</dt>
  <dd>Structure of the page</dd>
  <dt>CSS</dt>
  <dd>Style of the page</dd>
</dl>
```

### Nested list

- A nested list is a list placed inside another list.
- Can use it when an item has sub-items, like a main category with its own sub-points.
  
```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </li>
  <li>Backend</li>
</ul>
```

## Tables

Tables display data in rows and columns.

```html
<table border="1">
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Asha</td>
      <td>22</td>
      <td>Kochi</td>
    </tr>
    <tr>
      <td>Ravi</td>
      <td>25</td>
      <td>Thrissur</td>
    </tr>
  </tbody>
</table>
```

| Tag | Meaning |
|-----|---------|
| `<table>` | The whole table |
| `<thead>` | Header section |
| `<tbody>` | Body section |
| `<tfoot>` | Footer section |
| `<tr>` | Table row |
| `<th>` | Header cell (bold and centered by default) |
| `<td>` | Data cell |

**Merging cells:**

- colspan:- makes a table cell stretch across multiple columns, e.g. `<td colspan="2">` takes the width of two columns.

- rowspan:- makes a table cell stretch across multiple rows, e.g. `<td rowspan="2">` takes the height of two rows.

```html
<td colspan="2">Spans 2 columns</td>
<td rowspan="2">Spans 2 rows</td>
```

Use tables for data only, not for page layout.

## Forms

A form collects information from users and sends it somewhere.

```html
<form action="/submit" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" />

  <button type="submit">Send</button>
</form>
```

| Attribute | Meaning |
|-----------|---------|
| `action` | URL where the data is sent |
| `method` | `get` (data in the URL) or `post` (data in the request body) |

**Key points:**
- `<label>` describes an input. The label's `for` must match the input's `id`.
- `name` is required for the value to be sent with the form.
- Use `post` for sensitive data like passwords.

## Inputs

The `<input>` tag creates a field. The `type` attribute decides what kind.

```html
<input type="text" placeholder="Your name" />
<input type="email" placeholder="Email" />
<input type="password" placeholder="Password" />
<input type="number" min="1" max="10" />
<input type="date" />
<input type="checkbox" id="agree" />
<input type="radio" name="gender" value="male" />
<input type="file" />
<input type="color" />
<input type="range" min="0" max="100" />
```

**Radio buttons** with the same `name` form a group where only one can be chosen:

```html
<input type="radio" id="m" name="gender" value="male" />
<label for="m">Male</label>

<input type="radio" id="f" name="gender" value="female" />
<label for="f">Female</label>
```

**Useful attributes:**

| Attribute | Purpose |
|-----------|---------|
| `placeholder` | Hint text inside the field |
| `required` | Field must be filled |
| `disabled` | Field cannot be used |
| `readonly` | Value can't be changed |
| `value` | Default value |
| `maxlength` | Maximum characters |

**Other form elements:**

```html
<!-- Multi-line text -->
<textarea rows="4" cols="30"></textarea>

<!-- Dropdown -->
<select name="course">
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="js">JavaScript</option>
</select>
```

## Buttons

The `<button>` tag creates a clickable button.

```html
<button>Click me</button>
```

**Types:**

```html
<button type="submit">Submit</button> <!-- sends the form -->
<button type="reset">Reset</button>   <!-- clears the form -->
<button type="button">Normal</button> <!-- does nothing by itself; used with JavaScript -->
```

**Disabled button:**

```html
<button disabled>Can't click</button>
```

**`<button>` vs `<input type="button">`:** `<button>` can contain text, icons or images, so it is more flexible.

**Complete example form:**

```html
<form action="/register" method="post">
  <label for="user">Username:</label>
  <input type="text" id="user" name="user" required />

  <label for="pass">Password:</label>
  <input type="password" id="pass" name="pass" required />

  <button type="submit">Register</button>
</form>
```
