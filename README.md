# 📘 GitHub Markdown (MD) Feature Demo

This file demonstrates **GitHub Flavored Markdown (GFM)** features.  
Use it to learn, teach, or show what `.md` files can do inside a GitHub repository.

---

## 📑 Table of Contents
- [📘 GitHub Markdown (MD) Feature Demo](#-github-markdown-md-feature-demo)
  - [📑 Table of Contents](#-table-of-contents)
  - [🔠 Headings](#-headings)
- [H1 Heading](#h1-heading)
  - [H2 Heading](#h2-heading)
    - [H3 Heading](#h3-heading)
      - [H4 Heading](#h4-heading)
  - [✍️ Text Formatting](#️-text-formatting)
  - [📋 Lists](#-lists)
    - [Unordered List](#unordered-list)
    - [Ordered List](#ordered-list)
  - [🔗 Links \& Images](#-links--images)
    - [Links](#links)
    - [Images](#images)
  - [💻 Code Blocks](#-code-blocks)
    - [Inline Code](#inline-code)
    - [Code Block (Bash)](#code-block-bash)
    - [Code Block (JavaScript)](#code-block-javascript)
    - [Code Block (Python)](#code-block-python)
  - [📊 Tables](#-tables)
  - [☑️ Task Lists](#️-task-lists)
  - [💬 Blockquotes](#-blockquotes)
  - [🔽 Collapsible Sections](#-collapsible-sections)
    - [Hidden Content](#hidden-content)
  - [😄 Emoji](#-emoji)
  - [👥 Mentions \& References](#-mentions--references)
  - [➗ Math (Limited Support)](#-math-limited-support)
  - [📈 Mermaid Diagrams](#-mermaid-diagrams)
  - [🧩 HTML in Markdown](#-html-in-markdown)
  - [✅ End of Demo](#-end-of-demo)

---

## 🔠 Headings

# H1 Heading
## H2 Heading
### H3 Heading
#### H4 Heading

---

## ✍️ Text Formatting

- **Bold text**
- *Italic text*
- ***Bold and Italic***
- ~~Strikethrough~~
- `Inline code`
- <sub>Subscript</sub>
- <sup>Superscript</sup>

---

## 📋 Lists

### Unordered List
- Item A
- Item B
  - Sub-item B1
  - Sub-item B2

### Ordered List
1. First item
2. Second item
3. Third item

---

## 🔗 Links & Images

### Links
- [GitHub](https://github.com)
- [Markdown Guide](https://www.markdownguide.org)

### Images
![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

---

## 💻 Code Blocks

### Inline Code
Use `git status` to check repository status.

### Code Block (Bash)
```bash
git clone https://github.com/username/repo.git
cd repo
git status
```

### Code Block (JavaScript)
```javascript
function hello(name) {
  console.log(`Hello, ${name}!`);
}
hello("GitHub");
```

### Code Block (Python)
```python
def add(a, b):
    return a + b

print(add(3, 5))
```

---

## 📊 Tables

| Feature | Supported | Notes |
|--------|-----------|-------|
| Headings | ✅ | Multiple levels |
| Tables | ✅ | GitHub flavored |
| Mermaid | ✅ | GitHub only |
| HTML | ⚠️ | Limited support |

Alignment example:

| Left | Center | Right |
|:-----|:------:|------:|
| A | B | C |
| 1 | 2 | 3 |

---

## ☑️ Task Lists

- [x] Create repository
- [x] Add README.md
- [ ] Add documentation
- [ ] Publish release

---

## 💬 Blockquotes

> This is a blockquote  
>  
> Useful for notes, warnings, or callouts.

> **Tip:**  
> Markdown files are automatically rendered on GitHub.

---

## 🔽 Collapsible Sections

<details>
<summary>Click to expand</summary>

### Hidden Content
- This content is hidden by default
- You can include **Markdown**, lists, and code

```text
This is inside a collapsible section
```

</details>

---

## 😄 Emoji

GitHub supports emoji shortcodes:

🚀 🎯 ✅ ❌ ⚠️ 🔥 🧠 💡  
:rocket: :white_check_mark: :warning:

---

## 👥 Mentions & References

- Mention a user: `@github-username`
- Reference an issue: `#123`
- Reference a pull request: `#45`

Example:
> Fixed in PR #12 – thanks @octocat 🎉

---

## ➗ Math (Limited Support)

Inline math:
```
E = mc^2
```

Block math:
```
∫ x dx = x² / 2 + C
```

---

## 📈 Mermaid Diagrams

```mermaid
flowchart TD
    A[Start] --> B{Is it Markdown?}
    B -->|Yes| C[Render on GitHub]
    B -->|No| D[Plain Text]
    C --> E[Awesome Docs 🚀]
```

---

## 🧩 HTML in Markdown

<div style="border:1px solid #ddd; padding:10px; border-radius:6px;">
  <strong>Note:</strong> HTML works, but CSS support is limited on GitHub.
</div>

---

## ✅ End of Demo

You now saw **most of what GitHub Markdown can do** in a single file.
