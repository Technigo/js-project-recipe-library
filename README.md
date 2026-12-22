<div align="center">

<br />

# 🍰 Favorite Dessert

### _Search, filter and save dessert recipes_

<br />

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-0018A8?style=flat-square&logo=javascript&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-Modular-CF649A?style=flat-square&logo=sass&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Semantic-0018A8?style=flat-square&logo=html5&logoColor=white)
![Spoonacular](https://img.shields.io/badge/Spoonacular-API-F5A300?style=flat-square)
![Netlify](https://img.shields.io/badge/Netlify-Deployed-0018A8?style=flat-square&logo=netlify&logoColor=white)

<br />

> A colourful recipe app with real data from the **Spoonacular API**.
> Find a dessert, sort the list, and keep the ones you love.

<br />

🌐 **Live demo →** [favorate-dessert.netlify.app](https://favorate-dessert.netlify.app/)

<br />

🎓 _Built during the **Technigo JavaScript Development Bootcamp**._

<br />

![Favorite Dessert website](website-screenshot/Screenshot.png)

<br />

</div>

---

## ✨ Features

- **🔍 Search** — find a dessert by name
- **🍽️ Cuisine filter** — British, Chinese, Indian or all
- **↕️ Sorting** — up, down, by popularity or random
- **❤️ Favorites** — saved in the browser
- **🗄️ Smart cache** — API answers are kept, so the daily limit lasts longer
- **🧁 Demo data** — shown when the API limit is reached
- **📱 Responsive** — from 320 to 1600 px

---

## 🧰 Tools & Tech Stack

| Layer                | Tools                                      |
| -------------------- | ------------------------------------------ |
| **Markup & Styling** | HTML5, Sass, CSS Grid                      |
| **Logic**            | Vanilla JavaScript, `fetch`, `async/await` |
| **Data**             | Spoonacular API                            |
| **Storage**          | Browser `localStorage`                     |
| **Hosting**          | Netlify                                    |

---

## 📁 Project Structure

```
technigo-favorite-dessert/
├── index.html
├── js/                    # App logic
├── sass/
│   ├── abstracts/         # Variables, mixins and functions
│   ├── base/              # Reset and typography
│   ├── cards/             # Recipe cards
│   ├── components/        # Buttons and icons
│   └── layout/            # Page layout
├── css/                   # Compiled styles
└── website-screenshot/
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/technigo-favorite-dessert.git
cd technigo-favorite-dessert
```

**2. Open it**

Open `index.html` in a browser, or use Live Server in VS Code.

**3. Change the styles** (optional)

```bash
npm install
npm run sass
```

---

## 📝 What I Learned

- Getting data from a real API and handling errors
- Caching answers in `localStorage`
- Building the page from data with `map`, `filter` and `sort`
- Designing loading and empty states

---

## 🔜 Next Steps

- A detailed recipe view
- Dietary filters
- Better accessibility

---

<div align="center">

<br />

Life is short, eat dessert first 🍰

</div>
