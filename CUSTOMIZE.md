# Customize your website (optional)

If you've already published your website using the [main guide](README.md), try these edits. Save each change with **Commit changes** and wait for Pages to publish it before refreshing.

## 1. Change the colors

Open `style.css`. At the top, replace the five color values in `:root`. Keep the semicolons.

| Variable | Purpose | Dark example |
| --- | --- | --- |
| `--background` | Page background | `#101418` |
| `--surface` | Link cards | `#1c2229` |
| `--text` | Main text | `#f2eee8` |
| `--muted` | Secondary text | `#b7c1cc` |
| `--accent` | Highlights | `#e3b67c` |

For this dark palette, also change the avatar's `color: white;` to `color: #101418;` for readable initials. Check that all text is easy to read.

## 2. Add a profile photo

1. In your repository, select **Add file → Upload files**.
2. Upload a photo you own named `profile.jpg`. Prefer a small image (around 300–600 pixels wide). Commit it.
3. In `index.html`, replace the initials element with:

```html
<img class="avatar" src="profile.jpg" alt="Portrait of Fahad Almarri">
```

Replace Fahad Almarri with your name. The file name must match exactly, including capitalization.

## 3. Add or remove links

Inside the existing list, duplicate one list item and edit its address and label:

```html
<li><a href="https://fxalmarri.com/">My portfolio <span>Selected work</span></a></li>
```

Replace Fahad's example URL with your own. Delete the entire list item to hide a link.

To add an email link, use `mailto:almarrif3355@gmail.com` as its address. Replace Fahad's example email with your own. Only publish an email you are comfortable making public.

## 4. Add a project or a short introduction

Copy the existing About me section inside `main`, give the new heading a unique ID, and change its text. Example:

```html
<section class="about" aria-labelledby="projects-title">
  <h2 id="projects-title">Projects</h2>
  <p>My personal website — fxalmarri.com.</p>
</section>
```

## 5. Add a gentle animation

Add this to the bottom of `style.css`. Visitors who prefer reduced motion will not see it.

```css
@media (prefers-reduced-motion: no-preference) {
  .links a { transition: transform 160ms ease; }
  .links a:hover { transform: translateY(-2px); }
}
```

## 6. Final check

- Open the website on your phone and computer.
- Open every link, check your spelling, and make sure the text is readable.
- Remove unused sections and default example content.
- Keep photos small and avoid distracting animations.
- Never publish passwords, API keys, private documents or personal details you want to keep private.

Learn more: [HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content) and [CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics).
