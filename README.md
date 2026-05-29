# The Fraternal Order Of Eagles-Philippine Eagle – UAE Region 1
**Official Website of the Fraternal Order of Eagles Philippine Eagle UAE Region 1**

---

## 🚀 How to Deploy to GitHub Pages

### Step 1 – Create a GitHub Repository
1. Go to [github.com](https://github.com) and sign in.
2. Click **New Repository**.
3. Name it: `foe-philippine-eagles-uae` (or any name you prefer).
4. Set it to **Public**.
5. Click **Create Repository**.

### Step 2 – Upload the Files
1. On your new repository page, click **uploading an existing file**.
2. Upload ALL files and folders:
   - `index.html`
   - `css/style.css`
   - `js/main.js`
   - `README.md`
3. Click **Commit changes**.

### Step 3 – Enable GitHub Pages
1. Go to your repository **Settings** tab.
2. Click **Pages** in the left sidebar.
3. Under **Source**, select `Deploy from a branch`.
4. Select branch: `main`, folder: `/ (root)`.
5. Click **Save**.
6. Your site will be live at: `https://YOUR-USERNAME.github.io/foe-philippine-eagles-uae/`

---

## ✏️ How to Customize the Website

### Update Officer Names
Open `index.html` and find the **Officers & Members** section. Replace `[ Name ]` with actual names.

### Add Real Photos to Gallery
In `index.html`, find the **Photo Gallery** section. Replace each `<div class="gallery-item placeholder">` with:
```html
<div class="gallery-item">
  <img src="images/your-photo.jpg" alt="Description of photo" style="width:100%; height:100%; object-fit:cover;" />
</div>
```
Put your photos in the `images/` folder.

### Update Upcoming Events
Find the **Upcoming Events** section and update the month, day, event name, and description.

### Enable the Contact Form
1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a new form and copy your form ID.
3. In `index.html`, find: `action="https://formspree.io/f/your-form-id"`
4. Replace `your-form-id` with your actual Formspree form ID.

### Update Social Media Links
Find the Contact section and replace `href="#"` with your actual Facebook page URL.

### Change Email Address
Replace `foe.philippineeagles.uae@gmail.com` with your actual email.

---

## 📁 File Structure
```
foe-website/
├── index.html       ← Main website file (edit this)
├── css/
│   └── style.css    ← All styles (colors, fonts, layout)
├── js/
│   └── main.js      ← Animations and interactivity
├── images/          ← Put your photos here
└── README.md        ← This file
```

---

*"People Helping People" – Fraternal Order of Eagles*
