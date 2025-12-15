<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Имя Автора — Официальный сайт</title>
  <meta name="description" content="Биография автора и книги." />
  <style>
    :root{
      --bg:#0f1115;
      --card:#151925;
      --text:#e9eefc;
      --muted:#a8b2d1;
      --accent:#6ea8ff;
      --border:rgba(255,255,255,.10);
      --shadow:0 10px 30px rgba(0,0,0,.35);
      --radius:18px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: radial-gradient(1200px 600px at 20% 0%, rgba(110,168,255,.18), transparent 60%),
                  radial-gradient(900px 600px at 90% 20%, rgba(170,110,255,.14), transparent 55%),
                  var(--bg);
      color:var(--text);
      line-height:1.5;
    }
    a{color:inherit}
    .wrap{max-width:1100px;margin:0 auto;padding:24px}
    header{
      position:sticky; top:0;
      backdrop-filter: blur(10px);
      background: rgba(15,17,21,.55);
      border-bottom:1px solid var(--border);
      z-index:10;
    }
    .nav{
      display:flex;align-items:center;justify-content:space-between;
      gap:16px;padding:14px 24px;max-width:1100px;margin:0 auto;
    }
    .brand{display:flex;align-items:center;gap:12px;text-decoration:none}
    .logo{
      width:40px;height:40px;border-radius:12px;
      background: linear-gradient(135deg, rgba(110,168,255,.9), rgba(170,110,255,.75));
      box-shadow: var(--shadow);
    }
    .brand b{font-size:16px;letter-spacing:.2px}
    .menu{display:flex;gap:14px;flex-wrap:wrap}
    .menu a{
      text-decoration:none;
      padding:10px 12px;border-radius:12px;
      color:var(--muted);
      border:1px solid transparent;
    }
    .menu a:hover{
      color:var(--text);
      border-color:var(--border);
      background: rgba(255,255,255,.04);
    }

    .hero{
      padding:34px 0 18px;
      display:grid;
      grid-template-columns: 1.1fr .9fr;
      gap:18px;
      align-items:stretch;
    }
    @media (max-width: 860px){
      .hero{grid-template-columns:1fr}
    }
    .card{
      background: rgba(21,25,37,.86);
      border:1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:20px;
    }
    .h1{font-size:34px;line-height:1.1;margin:0 0 10px}
    .muted{color:var(--muted)}
    .chips{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
    .chip{
      font-size:13px;
      padding:8px 10px;
      border-radius:999px;
      border:1px solid var(--border);
      background: rgba(255,255,255,.03);
      color:var(--muted);
    }

    .author{
      display:flex;gap:16px;align-items:flex-start;
    }
    .avatar{
      width:92px;height:92px;border-radius:18px;
      background: rgba(255,255,255,.06);
      border:1px solid var(--border);
      flex:0 0 auto;
      display:grid;place-items:center;
      color:rgba(255,255,255,.35);
      font-weight:700;
    }
    .actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
    .btn{
      display:inline-flex;align-items:center;justify-content:center;
      gap:8px;
      padding:11px 14px;
      border-radius:14px;
      border:1px solid var(--border);
      text-decoration:none;
      color:var(--text);
      background: rgba(255,255,255,.04);
    }
    .btn.primary{
      border-color: rgba(110,168,255,.45);
      background: rgba(110,168,255,.14);
    }
    .btn:hover{transform: translateY(-1px)}
    .section-title{
      margin:26px 0 12px;
      font-size:18px;
      color:var(--text);
      letter-spacing:.2px;
    }

    .books{
      display:grid;
      grid-template-columns: repeat(2, minmax(0,1fr));
      gap:18px;
    }
    @media (max-width: 860px){
      .books{grid-template-columns:1fr}
    }
    .book{
      display:grid;
      grid-template-columns: 120px 1fr;
      gap:14px;
      align-items:start;
    }
    .cover{
      width:120px;height:170px;border-radius:14px;
      background: rgba(255,255,255,.06);
      border:1px solid var(--border);
      display:grid;place-items:center;
      color:rgba(255,255,255,.35);
      font-weight:700;
    }
    .book h3{margin:0 0 6px;font-size:18px}
    .meta{font-size:13px;color:var(--muted);margin-bottom:10px}
    footer{
      margin-top:26px;
      padding:18px 0 30px;
      color:var(--muted);
      font-size:13px;
      border-top:1px solid var(--border);
    }
    .contacts{display:flex;gap:12px;flex-wrap:wrap;margin-top:10px}
    .contacts a{color:var(--muted);text-decoration:none}
    .contacts a:hover{color:var(--text)}
  </style>
</head>

<body>
  <header>
    <div class="nav">
      <a class="brand" href="#top">
        <div class="logo" aria-hidden="true"></div>
        <div>
          <b>Имя Автора</b><br />
          <span class="muted" style="font-size:12px;">Писатель</span>
        </div>
      </a>
      <nav class="menu" aria-label="Навигация">
        <a href="#bio">Биография</a>
        <a href="#books">Книги</a>
        <a href="#contacts">Контакты</a>
      </nav>
    </div>
  </header>

  <main id="top" class="wrap">
    <section class="hero">
      <div class="card" id="bio">
        <h1 class="h1">Имя Автора</h1>
        <p class="muted" style="margin:0 0 12px;">
          Здесь 2–4 предложения о тебе: чем пишешь, о чём твои истории, что важно читателю.
        </p>

        <div class="author">
          <div class="avatar" title="Фото автора">Фото</div>
          <div>
            <p style="margin:0 0 10px;">
              Короткая биография (5–10 строк). Можно: город/страна, жанры, ключевые темы,
              что уже написано, чем сейчас занимаешься.
            </p>
            <div class="chips">
              <span class="chip">Жанр: фэнтези / реализм</span>
              <span class="chip">2 книги</span>
              <span class="chip">Новые главы — в работе</span>
            </div>
            <div class="actions">
              <a class="btn primary" href="#books">Смотреть книги</a>
              <a class="btn" href="#contacts">Связаться</a>
            </div>
          </div>
        </div>
      </div>

      <aside class="card">
        <div class="section-title" style="margin-top:0;">Коротко</div>
        <p class="muted" style="margin:0 0 10px;">
          Блок для цитаты, отзыва, анонса новой книги или ближайших планов.
        </p>
        <div class="section-title">Сейчас в работе</div>
        <ul class="muted" style="margin:8px 0 0; padding-left:18px;">
          <li>Новая глава / новый проект</li>
          <li>Публикации / посты</li>
          <li>Новости для читателей</li>
        </ul>
      </aside>
    </section>

    <div class="section-title" id="books">Мои книги</div>
    <section class="books">
      <article class="card book">
        <div class="cover" title="Обложка книги 1">Обложка</div>
        <div>
          <h3>Название книги 1</h3>
          <div class="meta">Жанр • Год • Статус (издано / в процессе)</div>
          <p class="muted" style="margin:0 0 12px;">
            3–6 строк простого описания: о чём книга, кто главный герой, что ждёт читателя.
          </p>
          <div class="actions">
            <a class="btn primary" href="#" aria-label="Купить книгу 1">Купить</a>
            <a class="btn" href="#" aria-label="Читать фрагмент книги 1">Фрагмент</a>
          </div>
        </div>
      </article>

      <article class="card book">
        <div class="cover" title="Обложка книги 2">Обложка</div>
        <div>
          <h3>Название книги 2</h3>
          <div class="meta">Жанр • Год • Статус</div>
          <p class="muted" style="margin:0 0 12px;">
            Короткое описание второй книги. Можно сделать другой акцент: атмосфера, тема, конфликт.
          </p>
          <div class="actions">
            <a class="btn primary" href="#" aria-label="Купить книгу 2">Купить</a>
            <a class="btn" href="#" aria-label="Читать фрагмент книги 2">Фрагмент</a>
          </div>
        </div>
      </article>
    </section>

    <footer id="contacts">
      <b style="color:var(--text);">Контакты</b>
      <div class="contacts">
        <a href="#" title="Telegram">Telegram</a>
        <a href="#" title="Email">Email</a>
        <a href="#" title="VK/Instagram/другое">Соцсеть</a>
      </div>
      <div style="margin-top:10px;">© <span id="y"></span> Имя Автора</div>
    </footer>
  </main>

  <script>
    document.getElementById('y').textContent = new Date().getFullYear();
  </script>
</body>
</html>
