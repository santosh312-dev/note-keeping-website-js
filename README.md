# 📝 Note Keeping Website (JavaScript)

A simple and responsive **Note Keeping Web App** built using **HTML, CSS, and JavaScript**.  
This project allows users to create, view, and delete notes directly in the browser using local storage.

---

## 🚀 Features

- Add new notes instantly
- Delete unwanted notes
- Data stored in browser (LocalStorage)
- Notes persist after refresh
- Simple and clean UI
- Beginner-friendly JavaScript project

---

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Browser LocalStorage API

---

## 📁 Project Structure

```

note-keeping-website-js/
│── index.html
│── style.css
│── script.js
│── images/
│   ├── screenshot1.png
│   ├── screenshot2.png
│── README.md

````id="notesstructure01"

---

## 🖼️ Screenshots

### Main Interface
![Home Screen](images/screenshot1.png)

### Notes View
![Notes Display](images/screenshot2.png)

---

## ▶️ Live Project / GitHub

🔗 Repository: https://github.com/santosh312-dev/note-keeping-website-js

---

## 💡 How It Works

- User enters a note in input field
- JavaScript saves it to `localStorage`
- Notes are rendered dynamically on page load
- Delete button removes selected note

Example logic:

```javascript id="noteslogic01"
let notes = JSON.parse(localStorage.getItem("notes")) || [];

function addNote(text) {
    notes.push(text);
    localStorage.setItem("notes", JSON.stringify(notes));
    displayNotes();
}

function deleteNote(index) {
    notes.splice(index, 1);
    localStorage.setItem("notes", JSON.stringify(notes));
    displayNotes();
}
```

---

## 🎯 Future Improvements

- Edit notes feature
- Search notes functionality
- Categories / tags system
- Dark mode
- Cloud sync support

---

## 👨‍💻 Author

Built with ❤️ using HTML, CSS, and JavaScript.

GitHub: https://github.com/santosh312-dev

---

## 📜 License

This project is open-source and free to use.
