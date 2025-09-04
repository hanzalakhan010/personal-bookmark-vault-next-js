

# Personal Bookmark Vault

A minimal Next.js project to manage personal bookmarks. Built to explore **server-side rendering (SSR)**, **client/server component division**, and **JSON file persistence**.

## Features

* 📑 **Bookmarks List**:

  * `/` page shows all saved bookmarks.
  * Rendered using **server components** for fast SSR.

* ➕ **Add Bookmarks**:

  * `/add` page contains a **client-side form** with validation.
  * Submits new bookmarks to the backend.

* 💾 **Local JSON Database**:

  * Bookmarks are stored in `bookmarks.json`.
  * No external database required.

* 🏷️ **Stretch Goal** (optional):

  * Add **tags** to bookmarks.
  * Filter bookmarks by tag.

## Tech Stack

* **Next.js (App Router)** – for SSR and component separation.
* **React** – client-side form handling.
* **Tailwind CSS** *(optional)* – for styling.
* **File System API** – for reading/writing `bookmarks.json`.

## Project Structure

```
personal-bookmark-vault/
│── app/
│   ├── page.tsx        # Homepage (server component) - list of bookmarks
│   ├── add/page.tsx    # Add new bookmark (client component form)
│── lib/
│   └── bookmarks.ts    # Helper functions for reading/writing bookmarks.json
│── public/
│── bookmarks.json      # Local JSON database
│── package.json
│── README.md
```

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/personal-bookmark-vault.git
cd personal-bookmark-vault
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

Visit: [http://localhost:3000](http://localhost:3000)

### 4. Build for production

```bash
npm run build
npm start
```

## Example `bookmarks.json`

```json
[
  {
    "id": 1,
    "title": "Next.js Docs",
    "url": "https://nextjs.org/docs",
    "tags": ["nextjs", "docs"]
  },
  {
    "id": 2,
    "title": "MDN Web Docs",
    "url": "https://developer.mozilla.org",
    "tags": ["reference", "javascript"]
  }
]
```

## Future Enhancements

* Tag-based filtering UI.
* Bookmark editing and deletion.
* Authentication for private bookmarks.
* Sync with cloud storage.

---

This project is intentionally lightweight but covers the **core concepts of modern full-stack Next.js**: SSR, client/server separation, and file-based persistence.