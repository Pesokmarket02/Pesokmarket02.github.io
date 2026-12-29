<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Pesokmarket — песок, щебень и сыпучие материалы с доставкой">
    <title>Pesokmarket — песок и сыпучие материалы</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: Arial, sans-serif;
            background: #faf6f0;
            color: #3b2f24;
            line-height: 1.6;
        }

        /* Шапка */
        header {
            background: linear-gradient(135deg, #c8952f, #a06e1c);
            color: #fff;
            text-align: center;
            padding: 60px 20px;
        }
        header h1 { font-size: 2.2em; margin-bottom: 8px; }
        header p { font-size: 1.1em; opacity: 0.9; }

        /* Меню */
        nav {
            background: #3b2f24;
            text-align: center;
            padding: 12px;
            position: sticky;
            top: 0;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 12px;
            font-weight: bold;
        }
        nav a:hover { color: #e8b349; }

        /* Общие блоки */
        section {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
        }
        section h2 {
            color: #a06e1c;
            margin-bottom: 20px;
            border-bottom: 3px solid #e8b349;
            display: inline-block;
            padding-bottom: 4px;
        }

        /* Каталог */
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
        }
        .card {
            background: #fff;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 3px 8px rgba(0,0,0,0.08);
        }
        .card h3 { margin-bottom: 8px; }
        .price {
            font-size: 1.3em;
            font-weight: bold;
            color: #a06e1c;
            margin: 10px 0;
        }
        .btn {
            display: inline-block;
            background: #a06e1c;
            color: #fff;
            padding: 10px 18px;
            border-radius: 8px;
            text-decoration: none;
        }
        .btn:hover { background: #7d5414; }

        /* Преимущества */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
        }
        .feature {
            background: #fff;
            border-left: 4px solid #e8b349;
            padding: 14px 16px;
            border-radius: 8px;
        }

        /* Контакты */
        .contacts p { margin-bottom: 8px; }

        footer {
            background: #3b2f24;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Pesokmarket</h1>
        <p>Песок, щебень и сыпучие материалы с доставкой на объект</p>
    </header>

    <nav>
        <a href="#catalog">Каталог</a>
        <a href="#about">О нас</a>
        <a href="#delivery">Доставка</a>
        <a href="#contacts">Контакты</a>
    </nav>

    <section id="catalog">
        <h2>Каталог</h2>
        <div class="products">
            <div class="card">
                <h3>Песок карьерный</h3>
                <p>Для планировки участка и подсыпки. Фракция 0–2 мм.</p>
                <div class="price">от 450 ₽/м³</div>
                <a class="btn" href="#contacts">Заказать</a>
            </div>
            <div class="card">
                <h3>Песок речной</h3>
                <p>Чистый, промытый — для бетона и штукатурки.</p>
                <div class="price">от 650 ₽/м³</div>
                <a class="btn" href="#contacts">Заказать</a>
            </div>
            <div class="card">
                <h3>Щебень гранитный</h3>
                <p>Фракции 5–20 и 20–40 мм. Для дорог и фундаментов.</p>
                <div class="price">от 1 900 ₽/м³</div>
                <a class="btn" href="#contacts">Заказать</a>
            </div>
        </div>
    </section>

    <section id="about">
        <h2>О нас</h2>
        <p>Pesokmarket — поставщик сыпучих строительных материалов. Работаем с частными заказчиками и строительными компаниями, отгружаем от одного кубометра до фуры.</p>
    </section>

    <section id="delivery">
        <h2>Доставка</h2>
        <div class="features">
            <div class="feature">Собственный транспорт: от ЗИЛа до самосвалов 20 м³</div>
            <div class="feature">Доставка в день заказа при заявке до 14:00</div>
            <div class="feature">Взвешивание и документы на каждую машину</div>
        </div>
    </section>

    <section id="contacts" class="contacts">
        <h2>Контакты</h2>
        <p>Телефон: +7 (000) 000-00-00</p>
        <p>Часы работы: ежедневно с 8:00 до 20:00</p>
        <p>Email: info@pesokmarket.ru</p>
    </section>

    <footer>
        © 2026 Pesokmarket. Все права защищены.
    </footer>

</body>
</html>
