<!-- mg-header -->
<p align="center">
  <img src=".github/banner.svg" alt="PhoneBook banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/localStorage-5EE38F?style=for-the-badge&logo=databricks&logoColor=black" alt="localStorage" />
</p>

<p align="center">
  <a href="https://mohitgora950.github.io"><b>🌐 Portfolio</b></a> · <a href="https://github.com/mohitgora950"><b>👤 More projects</b></a> · <a href="https://www.linkedin.com/in/mohit-goraaaa1234/"><b>💼 LinkedIn</b></a> · <a href="mailto:mohitgora950@gmail.com"><b>📫 Hire me</b></a>
</p>
<!-- /mg-header -->

## 📒 About

**PhoneBook** is a small contact manager that runs entirely in the browser. It covers the full **CRUD** cycle
(create, read, update, delete) with plain JavaScript and saves everything to `localStorage`, so your contacts
are still there after a page refresh. There is no backend and nothing to install.

## ✨ Features

- ➕ **Add** a contact with a name, phone number and optional email
- ✏️ **Edit** any contact: click *Edit*, change the fields, press *Save*
- 🗑️ **Delete** with a confirmation prompt
- 💾 **Persists** in `localStorage`, so data survives reloads
- ✅ **Validation**: name and phone number are required
- 🔢 Auto-incrementing IDs that stay unique after deletions

## 🚀 Run it

```bash
git clone https://github.com/mohitgora950/phoneBook.git
cd phoneBook
# then open index.html in any browser
```

## 🧠 How it works

| Function | What it does |
|---|---|
| `saveContact()` | Adds a new contact, or updates the one being edited |
| `viewContacts()` | Re-renders the contact table from the in-memory list |
| `editContact(id)` | Loads a contact into the form for editing |
| `deleteContact(id)` | Removes a contact after confirmation |
| `updateLocalStorage()` | Writes the list back to `localStorage` |

## 📁 Structure

```
phoneBook/
├── index.html   # form + contact table
└── script.js    # CRUD logic and localStorage persistence
```

## 🛣️ Ideas for next steps

- 🔍 Live search and sort by name
- 🎨 Responsive styling
- 📤 Import / export contacts as CSV or vCard

## 🤝 Contributing

Students are welcome to fork this as a starting point for learning DOM manipulation and `localStorage`. PRs are welcome.

---

<p align="center">Made by <a href="https://github.com/mohitgora950"><b>Mohit Gora</b></a></p>
