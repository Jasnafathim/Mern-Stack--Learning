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

**Related tags:**

```html
<br>                 <!-- line break -->
<hr>                 <!-- horizontal line -->
<strong>Bold</strong> <!-- important text -->
<em>Italic</em>       <!-- emphasized text -->
```

Extra spaces and line breaks in your HTML code are collapsed into a single space by the browser.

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
- There are three main types of lists in HTML: unordered lists (<ul>), ordered lists (<ol>), and description lists (<dl>).

### Unordered list (bullets)

- An unordered list starts with the <ul> tag. Each list item starts with the <li> tag.
- The list items will be marked with bullets (small black circles) by default

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

### Ordered list (numbers)

- An ordered list starts with the <ol> tag. Each list item starts with the <li> tag.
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
- The <dl> tag defines the description list, the <dt> tag defines the term (name), and the <dd> tag describes each term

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
