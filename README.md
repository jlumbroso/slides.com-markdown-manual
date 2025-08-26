# Complete Reveal.js Markdown Specification for Slides.com

## Overview
This document provides an exhaustive specification for creating presentations using Markdown format that can be converted to Reveal.js presentations via Slides.com. This format allows for rapid presentation authoring using plain text with special syntax for slides, formatting, and presentation features.

## Core Concepts

### 1. Slide Separation
**Primary Rule:** Slides are separated by three dashes on their own line.

```markdown
# First Slide
Content for the first slide

---

# Second Slide
Content for the second slide

---

# Third Slide
Content for the third slide
```

**Important Notes:**
- The separator must be exactly three dashes: `---`
- The separator must be on its own line with no other content
- Blank lines before and after the separator are recommended for clarity
- Do not use more or fewer than three dashes

### 2. Slide Attributes

Slide attributes control the appearance and behavior of individual slides. They are specified using HTML comments with special syntax immediately before the slide content.

**Syntax:** `<!-- .slide: attribute="value" attribute2="value2" -->`

#### 2.1 Background Attributes

**Background Color:**
```markdown
<!-- .slide: data-background-color="red" -->
# Colored Background Slide
```
- Accepts: CSS color values (hex, rgb, rgba, named colors)
- Examples: `"#FF0000"`, `"rgb(255,0,0)"`, `"rgba(255,0,0,0.5)"`, `"blue"`

**Background Image:**
```markdown
<!-- .slide: data-background-image="https://example.com/image.jpg" -->
# Image Background Slide
```
- Accepts: URL to image (jpg, png, gif, svg)
- Related attributes:
  - `data-background-size`: `"cover"` (default), `"contain"`, `"auto"`, or specific dimensions
  - `data-background-position`: CSS position value (default: `"center"`)
  - `data-background-repeat`: `"no-repeat"` (default), `"repeat"`, `"repeat-x"`, `"repeat-y"`
  - `data-background-opacity`: Number between 0-1 (default: 1)

**Background Video:**
```markdown
<!-- .slide: data-background-video="https://example.com/video.mp4" -->
# Video Background Slide
```
- Accepts: URL to video file (mp4, webm, ogg)
- Related attributes:
  - `data-background-video-loop`: `true` or `false`
  - `data-background-video-muted`: `true` or `false`
  - `data-background-size`: Same as image backgrounds

**Background Iframe:**
```markdown
<!-- .slide: data-background-iframe="https://example.com" -->
# Interactive Background Slide
```
- Embeds a webpage as the slide background
- Optional: `data-background-interactive` for interactive backgrounds

#### 2.2 Transition Attributes

```markdown
<!-- .slide: data-transition="zoom" -->
# Custom Transition Slide
```
Available transitions:
- `none` - No transition
- `fade` - Cross fade (default)
- `slide` - Slide horizontally
- `convex` - Slide at convex angle
- `concave` - Slide at concave angle
- `zoom` - Scale up/down

Transition speed: `data-transition-speed="fast"` (options: `default`, `fast`, `slow`)

#### 2.3 Other Slide Attributes

**Auto-animate:**
```markdown
<!-- .slide: data-auto-animate -->
# First State
<!-- .slide: data-auto-animate -->
# Second State
```

**Custom Classes and IDs:**
```markdown
<!-- .slide: class="special-slide" id="intro-slide" -->
# Special Slide
```

**Multiple Attributes Example:**
```markdown
<!-- .slide: data-background-color="#2B2B2B" data-transition="zoom" class="dark-theme" -->
# Combined Attributes
```

### 3. Markdown Formatting

#### 3.1 Headings
```markdown
# Heading 1 (Largest)
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6 (Smallest)
```

#### 3.2 Text Formatting
```markdown
**Bold text** or __Bold text__
*Italic text* or _Italic text_
***Bold and italic*** or ___Bold and italic___
~~Strikethrough text~~
`Inline code`
```

#### 3.3 Links
```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Title text")
<https://example.com> (Auto-link)
[Internal reference][ref]
[ref]: https://example.com
```

#### 3.4 Images
```markdown
![Alt text](image.jpg)
![Alt text](image.jpg "Title")
![Alt text][image-ref]
[image-ref]: image.jpg "Title"
```

#### 3.5 Lists

**Unordered Lists:**
```markdown
- Item one
- Item two
  - Nested item
  - Another nested item
- Item three

* Alternative bullet
+ Another alternative
```

**Ordered Lists:**
```markdown
1. First item
2. Second item
   1. Nested item
   2. Another nested
3. Third item

1. All can be 1
1. They auto-increment
1. For easier maintenance
```

**Task Lists:**
```markdown
- [ ] Unchecked item
- [x] Checked item
- [ ] Another unchecked
```

#### 3.6 Blockquotes
```markdown
> Single line quote

> Multi-line quote
> continues here
> and here

> Nested quotes
>> Can be nested
>>> Multiple levels deep
```

#### 3.7 Tables
```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |

| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:--------------:|--------------:|
| Left         | Center         | Right         |
```

#### 3.8 Code Blocks
````markdown
```javascript
function example() {
    return "Hello World";
}
```

```python
def example():
    return "Hello World"
```

```
No language specified
Plain code block
```
````

**With Line Highlighting (if supported):**
````markdown
```javascript [1-2|3|4]
let a = 1;
let b = 2;
let c = x => 1 + 2 + x;
c(3);
```
````

#### 3.9 Horizontal Rules
```markdown
Three or more hyphens, asterisks, or underscores:

---
***
___
```
**Note:** Be careful not to confuse with slide separators (exactly three dashes)

### 4. HTML in Markdown

HTML can be embedded directly in Markdown:

```markdown
<div class="custom-container">
  <p style="color: red;">Red text</p>
  <img src="image.jpg" width="200" />
</div>

Regular **Markdown** continues here
```

### 5. Special Features

#### 5.1 Fragment Animations
Using HTML comments to add reveal animations:

```markdown
- Item 1 <!-- .element: class="fragment" -->
- Item 2 <!-- .element: class="fragment" data-fragment-index="2" -->
- Item 3 <!-- .element: class="fragment" data-fragment-index="1" -->
```

Fragment styles:
- `fragment` - Default fade in
- `fragment fade-out`
- `fragment fade-up`
- `fragment fade-down`
- `fragment fade-left`
- `fragment fade-right`
- `fragment fade-in-then-out`
- `fragment fade-in-then-semi-out`
- `fragment grow`
- `fragment shrink`
- `fragment zoom-in`
- `fragment strike`
- `fragment highlight-red`
- `fragment highlight-green`
- `fragment highlight-blue`

#### 5.2 Speaker Notes
```markdown
# Slide Title

Content visible to audience

Note:
These are speaker notes. They won't be visible in the presentation
but will appear in speaker view.
```

#### 5.3 Element Attributes
Add attributes to specific Markdown elements:

```markdown
![Image](image.jpg) <!-- .element: class="r-stretch" -->
Text with custom class <!-- .element: class="custom-text" style="color: blue;" -->
```

### 6. Best Practices and Limitations

#### Best Practices:
1. **Consistency:** Use consistent indentation (prefer spaces over tabs)
2. **Spacing:** Add blank lines between different content types for clarity
3. **Simplicity:** Start simple, add complexity as needed
4. **Testing:** Preview your presentation frequently
5. **Backup:** Keep your Markdown source as it's the editable version

#### Common Limitations:
1. **Indentation Sensitivity:** Mixing tabs and spaces can break parsing
2. **Line Breaks:** Avoid consecutive blank lines within slide content
3. **Special Characters:** Escape special Markdown characters when needed: `\*`, `\_`, `\#`
4. **Complex Layouts:** For complex multi-column layouts, use HTML
5. **Separator Conflicts:** Ensure `---` is only used for slide separation

#### Escaping Characters:
```markdown
\# Not a heading
\* Not a bullet point
\_ Not italic
\` Not code
\| Not a table delimiter
```

### 7. Complete Example Presentation

```markdown
<!-- .slide: data-background-color="#1a1626" -->
# My Presentation
## A Complete Example
Author Name | Date

---

<!-- .slide: data-transition="zoom" -->
## Agenda

1. Introduction <!-- .element: class="fragment" -->
2. Main Content <!-- .element: class="fragment" -->
3. Conclusion <!-- .element: class="fragment" -->

Note:
Remember to cover all three points

---

## Text Formatting Examples

This is **bold** and this is *italic*.
This is ~~strikethrough~~ text.
This is `inline code`.

> "This is a blockquote"
> — Attribution

---

<!-- .slide: data-background-image="https://source.unsplash.com/random/1920x1080" -->
## Image Background

Content overlaid on image

---

## Code Example

    ```python
    def greet(name):
        """A simple greeting function"""
        return f"Hello, {name}!"

    print(greet("World"))
    ```

---

## Table Example

| Feature | Support | Notes |
|---------|---------|-------|
| Markdown | ✓ | Full support |
| HTML | ✓ | Can be embedded |
| LaTeX | ? | Depends on config |

---

<!-- .slide: data-background-color="green" data-transition="fade" -->
## Thank You!

[Contact](mailto:email@example.com) | [Website](https://example.com)
```

### 8. Advanced Tips for LLM Generation

When generating Reveal.js Markdown:

1. **Structure First:** Plan the slide flow before writing content
2. **One Concept Per Slide:** Keep slides focused and concise
3. **Visual Hierarchy:** Use heading levels consistently
4. **Progressive Disclosure:** Use fragments for step-by-step reveals
5. **Accessibility:** Always include alt text for images
6. **Responsive Design:** Consider different screen sizes
7. **Color Contrast:** Ensure text is readable on backgrounds
8. **Code Formatting:** Use appropriate language tags for syntax highlighting
9. **Link Validation:** Ensure all URLs are properly formatted
10. **Fallback Content:** Provide alternatives when using advanced features

This specification provides everything needed to generate fully-featured Reveal.js presentations using Markdown format compatible with Slides.com's converter.