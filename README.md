# 🎬 Movie App — Motanya Shadrack

> *Home for Great Minds to relax 📖 and chill 🍹*

A clean, responsive movie discovery web app built with vanilla HTML, CSS, and JavaScript. Browse popular, top-rated, and upcoming movies, filter by genre, and search for any title — all powered by the [TMDB API](https://www.themoviedb.org/).

---



## ✨ Features

- 🔥 **Popular Movies** — Browse what's trending right now
- ⭐ **Top Rated** — Discover critically acclaimed films
- 📅 **Upcoming** — See what's coming to theatres soon
- 🎭 **Genre Filter** — Filter by Action, Comedy, Drama, Romance, Horror, Sci-Fi
- 🔍 **Search** — Search any movie by title (press `Enter` to search)
- 📱 **Responsive Design** — Works great on desktop and mobile

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure & markup |
| CSS3 | Styling & layout |
| JavaScript (Vanilla) | Logic & API calls |
| [TMDB API](https://www.themoviedb.org/documentation/api) | Movie data source |
| [Font Awesome 6](https://fontawesome.com/) | Icons |

---

## 📁 Project Structure

```
Movie-App-Motanya-Shadrack/
└── LDE Movie-App/
    ├── index.html      # Main HTML structure
    ├── style.css       # Styling
    └── script.js       # JavaScript logic & API integration
```

---

## ⚙️ Getting Started

### Run Locally

No build tools needed — just open the project:

**Option 1 — Open directly in browser:**
```
Double-click index.html
```

**Option 2 — Using Node.js local server:**
```bash
node -e "const http=require('http'),fs=require('fs'),path=require('path');const dir=path.join(process.cwd(),'LDE Movie-App');const mime={'html':'text/html','css':'text/css','js':'application/javascript'};http.createServer((req,res)=>{let f=path.join(dir,req.url==='/'?'/index.html':req.url);fs.readFile(f,(e,d)=>{if(e){res.writeHead(404);res.end('Not Found');}else{const ext=path.extname(f).slice(1);res.writeHead(200,{'Content-Type':mime[ext]||'text/plain'});res.end(d);}});}).listen(3000,()=>console.log('Running at http://localhost:3000'));"
```
Then open **http://localhost:3000** in your browser.

---

## 🔑 API

This app uses the **TMDB (The Movie Database) API**.

- Base URL: `https://api.themoviedb.org/3`
- Image CDN: `https://image.tmdb.org/t/p/w500`
- Get your free API key at: [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)

> ⚠️ The API key is currently embedded in `script.js`. For production use, consider moving it to an environment variable or a backend proxy.

---

## 📸 Screenshots

> *(Add screenshots of your app here)*

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repo
2. Create your branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 👨‍💻 Author

**Motanya Shadrack**

- GitHub: [@shadrackmotanya](https://github.com/shadrackmotanya)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Built with ❤️ and JavaScript*
