## 🧑‍🏫 Student Task: GitHub Desktop Practice with 10 Commits

### 🪜 **Step 1: Setup GitHub Repository & Connect in GitHub Desktop**

1. Go to [https://github.com](https://github.com) → **New Repository**

   * Repository Name: `html-css-github-practice`
   * Keep it **public**
   * Do **not initialize with README or .gitignore**

2. Open **GitHub Desktop**

   * Click **File > Clone Repository**
   * Select the repository you just created
   * Choose local path: e.g. `Documents/github-practice`
   * Click **Clone**

3. Open the folder in VS Code

   * You’ll write your HTML/CSS here.

---

### 🪜 **Step 2: Make 10 Commits with Code Examples**

Each task = write some code → commit → push

---

#### ✅ **Commit 1: Add index.html**

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GitHub Practice</title>
</head>
<body>
</body>
</html>
```

🔖 Commit message: `Add basic HTML structure`

---

#### ✅ **Commit 2: Add global CSS file**

1. Create a new file: `style.css`
2. Link it in `index.html`:

```html
<head>
  <!-- ... -->
  <link rel="stylesheet" href="style.css">
</head>
```

🔖 Commit message: `Add global CSS file and link to HTML`

---

#### ✅ **Commit 3: Add CSS reset to style.css**

```css
/* style.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

🔖 Commit message: `Add global CSS reset`

---

#### ✅ **Commit 4: Add hero section HTML**

```html
<body>
  <section class="hero">
    <h1>Welcome to My Site</h1>
    <p>This is a practice project using GitHub Desktop.</p>
  </section>
</body>
```

🔖 Commit message: `Add hero section with title and description`

---

#### ✅ **Commit 5: Style hero section**

```css
/* style.css */
.hero {
  padding: 50px;
  background-color: #f0f0f0;
  text-align: center;
}
.hero h1 {
  font-size: 2rem;
}
.hero p {
  font-size: 1rem;
  color: #333;
}
```

🔖 Commit message: `Style hero section with padding and colors`

---

#### ✅ **Commit 6: Add a navigation bar**

```html
<body>
  <nav class="navbar">
    <a href="#">Home</a>
    <a href="#">About</a>
  </nav>
  <section class="hero">...</section>
</body>
```

🔖 Commit message: `Add navigation bar with two links`

---

#### ✅ **Commit 7: Style the navbar**

```css
.navbar {
  background-color: #333;
  padding: 10px;
  text-align: center;
}
.navbar a {
  color: white;
  margin: 0 15px;
  text-decoration: none;
}
```

🔖 Commit message: `Style navbar with background and link colors`

---

#### ✅ **Commit 8: Add footer**

```html
<footer class="footer">
  <p>© 2025 My Website</p>
</footer>
```

🔖 Commit message: `Add footer with copyright`

---

#### ✅ **Commit 9: Style the footer**

```css
.footer {
  background-color: #222;
  color: white;
  padding: 20px;
  text-align: center;
  margin-top: 50px;
}
```

🔖 Commit message: `Style footer with background and spacing`

---

#### ✅ **Commit 10: Final cleanup and responsive tweaks**

```css
/* style.css */
body {
  font-family: sans-serif;
  line-height: 1.6;
}
```

🔖 Commit message: `Final cleanup: Add font family and improve spacing`

---

### 🪜 **Step 3: Push All Changes to GitHub**

1. In GitHub Desktop → Click `Push origin` after each commit
2. You can push multiple commits at once too

---

### 🪜 **Step 4: Deploy with GitHub Pages**

1. Go to the **GitHub repo**
2. Click **Settings > Pages**
3. Under **Source**, select `main` branch, folder = `/ (root)`
4. Click **Save**

Wait a few seconds, after refresh and GitHub will give you a **live link**, e.g.
`https://yourusername.github.io/html-css-github-practice`

---

### ✅ Final Submission

send:
* 🔗 GitHub Repo link  `https://github.com/yourUsername/yourRepoName` 
* 🌐 Live GitHub Pages link - `https://yourusername.github.io/html-css-github-practice`
