# Product Showcase Gallery  

A responsive **product showcase gallery** built with **HTML, CSS, and JavaScript**.  
It features a **dark/light mode toggle**, smooth **fade-in animations**, and **interactive product cards** with hover effects.  

---

##  Features  

-  **Theme Toggle** – Switch seamlessly between **light** and **dark** modes with a slider toggle.  
-  **CSS Variables** – Colors and themes are defined using `:root` variables for easy customization.  
-  **Animations** – Smooth **fade-in effect** on load and interactive hover effects.  
-  **Responsive Design** – Flexible layout that adapts across devices with `flexbox` and `wrap`.  
-  **Showcase Cards** – Each product card contains an image, title, description, and a **call-to-action button**.  

---

##  Project Structure  

```
project-folder/
│── index.html        # Main HTML file
│── style.css         # Global and component styles
│── index.js         # Theme toggle JavaScript
│── images/           # Product images (bags, clothes, shoes)
│── README.md         # Project documentation
```

---

##  Technologies Used  

- **HTML** – Semantic structure (`header`, `main`, `div`, `button`)  
- **CSS** – Flexbox, variables, transitions, animations  
- **JavaScript  (** – Theme toggle functionality  

---

##  Theming  

The project uses **CSS custom properties** to handle theme switching:  

```css
:root {
  --bg-color: #ffffff;
  --text-color: #222222;
  --card-bg: #f5f5f5;
  --accent: #0077ff;
}

body.dark {
  --bg-color: #1e1e1e;
  --text-color: #f0f0f0;
  --card-bg: #2c2c2c;
  --accent: #66aaff;
}
```

Switching themes updates colors globally with smooth transitions.  

---

##  Preview  

### Light Mode  
![Light Mode Example](./images/light-preview.png)  

### Dark Mode  
![Dark Mode Example](./images/dark-preview.png)  

---

##  Usage  



---

##  Code Highlights  

### Theme Toggle (JS)  
```js
const toggle = document.getElementById('themeToggle');
toggle.addEventListener('change', () => {
  document.body.classList.toggle('dark', toggle.checked);
});
```

### Fade-in Animation (CSS)  
```css
@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

---

