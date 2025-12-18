&nbsp;   # Лабораторна робота 6



&nbsp;   \*\*Студент:\*\* Мельник Станіслав, Чаркін Дмитро, Пахольчук Максим

&nbsp;   \*\*Група:\*\*  ІПЗ-23



&nbsp;   ## 📋 Опис проєкту



Наш проєкт — це веб-застосунок, який реалізує роботу інтернет-магазину з можливістю реєстрації користувачів, авторизації, додавання товарів, оформлення замовлень та залишення відгуків.

Фронтенд взаємодіє з сервером через Flask REST API, яке забезпечує роботу з базою даних SQLite.





&nbsp;   ## 📁 Структура проєкту



&nbsp;   ```

&nbsp;   project/

├── templates/              # HTML сторінки (головна, каталог, кошик, адмінка…)

├── static/

│   ├── styles.css          # Стилі

│   └── scripts.js          # JS логіка

├── app.py                  # Головний файл Flask

├── models.py               # Робота з SQLite базою

├── routes/                 # API маршрути

│   ├── client.py

│   ├── shop.py

│   ├── feedback.py

│   └── api.py

├── db.sqlite               # База даних

├── README.md               # Опис проєкту

└── docker/                 # Docker-файли

&nbsp;   ├── Dockerfile

&nbsp;   ├── docker-compose.yml

&nbsp;   ├── docker-compose.prod.yml

&nbsp;   ├── docker-compose.dev.yml

&nbsp;   ├── 



&nbsp;   ```



&nbsp;   ## 🔌 API Endpoints



&nbsp;   Опишіть які ендпоінти використовуються:



&nbsp;   ### POST /register

&nbsp;   Реєстрація користувача.



&nbsp;   \*\*Відповідь:\*\*

&nbsp;   ```json

&nbsp;   \[

&nbsp;     {

&nbsp; "email": "test@gmail.com",

&nbsp; "password": "123456"

&nbsp;     }

&nbsp;   ]

&nbsp;   ```



&nbsp;   ### POST /login

&nbsp;   Створює новий запис.



&nbsp;   ### GET /products

&nbsp;   Отримання всіх товарів.



&nbsp;   \*\*Тіло запиту:\*\*

&nbsp;   ```json

&nbsp;   {

&nbsp;     "id": 1,

&nbsp;   "name": "Product 1",

&nbsp;   "price": 200,

&nbsp;   "image": "img1.jpg"  

&nbsp;   }

&nbsp;   ```

&nbsp;   ### POST /order

&nbsp;   Створення нового замовлення.

&nbsp;

&nbsp;   ### GET /feedback

&nbsp;   Отримання всіх відгуків.



&nbsp;   ### POST /feedback

&nbsp;   Створення нового відгуку.





&nbsp;   ## 📸 Скріншоти



&nbsp;   ### Головна сторінка

&nbsp;   !\[Скріншот головної сторінки](screenshots/головна/.png)



&nbsp;   ### Додавання запису

&nbsp;   !\[Скріншот форми](screenshots/офоррмлення замолень/.png)



&nbsp;   ### Повідомлення про успіх

&nbsp;   !\[Скріншот повідомлення](screenshots/повідомлення про успіх/.png)



&nbsp;   ### Головна сторінка

    !\[Скріншот головної сторінки](screenshots/адмін панель/.png)



&nbsp;   ### Головна сторінка

    !\[Скріншот головної сторінки](screenshots/каталог товарів/.png)



&nbsp;   ### Головна сторінка

    !\[Скріншот головної сторінки](screenshotsформа відгуків/.png)

&nbsp;   



&nbsp;   ## 🔗 Посилання

&nbsp;   - \[Посилання на GitHub](https://github.com/http15r5/lab06-flaskproject/issues/1#issue-3723118433)



&nbsp;   ## ✅ Висновки



&nbsp;   У ході виконання лабораторної роботи я навчився створювати веб-застосунок із використанням Flask, реалізовувати REST API, працювати з базою даних SQLite та відокремлювати логіку на модулі.

Також вдалося реалізувати маршрути для товарів, клієнтів, замовлень і відгуків.

Окремо була виконана інтеграція фронтенда з API, що дозволило будувати повноцінну динамічну веб-систему.

