# 🔓 Shobhit Logout

**One page. Many logouts.**

A simple and modern tool that helps you log out from multiple websites at once with a single click.

---

### ✨ Features

- Clean and modern dark UI
- One-click logout from many popular websites
- Real-time status (OK / Error)
- Shows total, success and failed count
- No auto-run (you control when it starts)
- Fully client-side (no data is collected)
- Easy to host on GitHub Pages

---

### ⚠️ Important Warning

Many modern websites have strong security (CSRF protection, SameSite cookies, etc.).  
Because of this, **not every logout will work**.

This tool tries its best, but you should always manually verify important accounts (especially email, banking, and social media).

---

### 🚀 How to Use

1. Open the website
2. Click the **Start Logout** button
3. Wait a few seconds
4. Check the status of each site

That’s it.

---

### 📦 How to Host Your Own Version (GitHub Pages)

1. Create a new repository on GitHub
2. Upload the `index.html` file
3. Go to **Settings → Pages**
4. Select branch: `main` (or `master`)
5. Click Save

Your site will be live at:  
`https://yourusername.github.io/repository-name`

---

### 🛠️ How It Works

The tool works by sending logout requests to different websites using:

- Hidden image requests (for GET logouts)
- Hidden form + iframe (for POST logouts)

It does **not** store any of your data. Everything runs only in your browser.

---

### 📁 Project Structure

```bash
├── index.html      # Main page
└── README.md       # This file
```

---

### 🙏 Credits

Inspired by the original [SuperLogout](https://github.com/superlogout/superlogout.github.io) project.

Completely redesigned and modernized by **Shobhit**.

---

### 📜 License

This project is open source.  
Feel free to use, modify, and share it.

---

### 💡 Want to Improve?

- Found a working logout URL?  
- Want to add more websites?  

Just open an issue or pull request.

---

Made with ❤️ by **Shobhit**
