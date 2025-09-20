# emamzadeh_mohamadreza
امامزاده محمد یکی از مهم ترین های بجنورد است
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>آستان مقدس امام‌زاده محمدرضا (ع)</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header class="site-header">
    <div class="logo">
      <img src="logo.png" alt="لوگوی امامزاده">
    </div>
    <h1>آستان مقدس امام‌زاده محمدرضا (ع)</h1>
    <div class="menu-icon" onclick="toggleMenu()">⋮</div>
    <div id="dropdown-menu" class="dropdown-menu">
      <label for="language">تغییر زبان:</label>
      <select id="language" onchange="changeLanguage(this.value)">
        <option value="fa">🇮🇷 فارسی</option>
        <option value="en">🇬🇧 English</option>
      </select>
    </div>
  </header>

  <main>
    <section class="intro">
      <h2>خوش آمدید</h2>
      <p>
        امام‌زاده محمدرضا (ع) واقع در روستای لنگر، یکی از زیارتگاه‌های تاریخی و معنوی استان خراسان شمالی است.
        این مکان مقدس با معماری تیموری و گنبد فیروزه‌ای، محل آرامش دل‌های عاشقان اهل بیت است.
      </p>
    </section>

    <section class="about">
      <h2>معرفی امام‌زاده</h2>
      <p>
        ایشان از نوادگان حضرت امام موسی کاظم (ع) هستند. بنای فعلی در دوره تیموریان ساخته شده و در دوره قاجار بازسازی شده است.
        این مکان در فهرست آثار ملی ایران ثبت شده است.
      </p>
    </section>
  </main>

  <footer>
    <p>© 2025 آستان مقدس امام‌زاده محمدرضا (ع) | طراحی توسط پریسا</p>
  </footer>

  <script>
    function toggleMenu() {
      const menu = document.getElementById("dropdown-menu");
      menu.classList.toggle("show");
    }

    function changeLanguage(lang) {
      alert("در نسخه نهایی، زبان سایت به " + (lang === "fa" ? "فارسی" : "انگلیسی") + " تغییر خواهد کرد.");
    }
  </script>

</body>
</html>body {
  font-family: 'Vazir', sans-serif;
  direction: rtl;
  background-color: #f9f9f9;
  margin: 0;
  padding: 0;
}

.site-header {
  background-color: #008080;
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 20px;
  position: relative;
}

.logo img {
  height: 50px;
}

.menu-icon {
  font-size: 24px;
  cursor: pointer;
}

.dropdown-menu {
  display: none;
  position: absolute;
  top: 60px;
  left: 20px;
  background-color: white;
  padding: 10px;
  border: 1px solid #ccc;
}

.dropdown-menu.show {
  display: block;
}

main {
  padding: 20px;
}

section {
  margin-bottom: 30px;
}

footer {
  background-color: #eee;
  text-align: center;
  padding: 10px;
  font-size: 14px;
}
