# Mytech DevFolio Blogger Theme 🚀

A highly premium, glassmorphism-inspired Blogger template designed specifically for developers, software engineers, and GitHub enthusiasts. Mytech DevFolio seamlessly integrates your GitHub repositories, Blogger posts, and professional details into a lightning-fast Single Page Application (SPA).

![Mytech DevFolio Preview](https://via.placeholder.com/800x450.png?text=Mytech+DevFolio+Blogger+Theme)

## ✨ Core Features

*   **🐙 GitHub API Integration:** Automatically fetches and showcases your latest GitHub repositories live on the homepage.
*   **📄 Live README Preview:** Clicking on a GitHub project opens a beautiful modal containing the project's exact `README.md`, parsed seamlessly into HTML.
*   **🌗 Dark & Light Mode:** Built-in sleek dark and light themes with a smooth toggle switch.
*   **📱 Mobile App-Like Experience:** Features a fixed bottom navigation bar on mobile devices for a native application feel.
*   **⚡ Lightning Fast & Lazy Loaded:** Integrated image lazy loading for optimal performance and bandwidth saving.
*   **🎨 Code Syntax Highlighting:** Uses Prism.js to beautifully highlight code blocks in your Blogger posts and GitHub READMEs.
*   **🔍 Real-time Search:** Instantly filter projects and posts dynamically without reloading the page.
*   **📈 SEO Optimized:** Open Graph tags dynamically adjust for every post, ensuring beautiful link previews on social media (Facebook, Twitter, WhatsApp).
*   **🎬 Splash Screen:** A premium animated loader welcomes users while background data fetches.

## 🛠️ Tech Stack

*   **HTML5 & XML:** Native Blogger template structure.
*   **Vanilla CSS3:** Custom styling utilizing CSS Variables for easy theming, flexbox, grid, and glassmorphism (backdrop-filter) effects.
*   **Vanilla JavaScript (ES6):** No heavy jQuery! Handles API fetching, DOM manipulation, SPA routing, and modal interactions natively.
*   **Libraries:** 
    *   `marked.js` (for parsing Markdown)
    *   `Prism.js` (for syntax highlighting)
    *   `FontAwesome` (for icons)

## 📥 Installation Guide

1.  **Download the Theme:** Download the `blogger_theme_final.xml` file from this repository.
2.  **Go to Blogger Dashboard:** Navigate to your Blogger admin panel.
3.  **Navigate to Theme:** Click on **Theme** in the left sidebar.
4.  **Edit HTML:** Click on the small dropdown arrow next to the "Customize" button and select **Edit HTML**.
5.  **Copy & Paste:** Delete all the existing code in the editor, and paste the entire code from `blogger_theme_final.xml`.
6.  **Save:** Click the Save button (floppy disk icon) at the top right.

## ⚙️ Configuration (How to customize)

To make this theme your own, open the XML file and update the following variables found in the `<head>` and `<script>` tags:

1.  **GitHub Username:** 
    Find `const GITHUB_USERNAME = 'A3hiK';` and change `'A3hiK'` to your own GitHub username.
2.  **Social Links:** 
    Search for `https://facebook.com/A3hiK` and `https://t.me/A3hiK` and replace them with your own links.
3.  **Copyright Text:**
    Search for `MyTechPro` and replace it with your brand name in the footer section.

## 📝 Writing Blog Posts

Because this is a Single Page Application (SPA), write your blog posts natively in Blogger. 
*   **Categories:** Label your posts with tags like `Android`, `Windows`, or `Web` to automatically categorize them in the sidebar tabs.
*   **Code Blocks:** If you share code, simply wrap it in `<pre><code> ... </code></pre>` inside the Blogger HTML editor. Prism.js will automatically highlight it!

## 📜 License

This project is licensed under the MIT License.

---
*Designed with ❤️ by [A3hiK](https://github.com/A3hiK)*
