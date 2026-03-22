# Лабораторная работа №4. Разработка плагина для WordPress

**Студент:** Novac Svetlana  
**Дисциплина:** CMS (WordPress)  
**Среда:** macOS, XAMPP, VS Code  
**Сайт:** Firebird («Вдохновение, творчество, свобода»)

---

## Цель работы

Освоить расширяемую модель данных WordPress: создать CPT (Custom Post Type), пользовательскую таксономию, метаданные с метабоксом в админ-панели, а также реализовать шорткод для отображения данных на сайте.

---

## Шаг 1. Подготовка среды

В локальной установке WordPress была открыта папка плагинов:
```
/Applications/XAMPP/xamppfiles/htdocs/wp_lab2/wp-content/plugins/
```

Создана директория плагина:
```
/plugins/usm-notes/
```

В файле `wp-config.php` проверена и подтверждена строка:
```php
define('WP_DEBUG', true);
```
<img width="331" height="93" alt="Снимок экрана 2026-03-22 в 15 35 08" src="https://github.com/user-attachments/assets/1c9a7355-cf08-425d-ab72-335e841f708f" />

---

## Шаг 2. Создание основного файла плагина

В папке `usm-notes` создан главный файл `usm-notes.php` с метаданными плагина:

<img width="384" height="156" alt="image" src="https://github.com/user-attachments/assets/dc872e61-3bd1-46ab-8f2a-33010ab72623" />

**Метаданные:**

<img width="468" height="194" alt="image" src="https://github.com/user-attachments/assets/0cf30143-b32c-4bb6-929f-98b3317845e8" />

Блок комментария в начале файла — это метаданные плагина. WordPress читает эти строки и отображает информацию на странице «Плагины» в админ-панели.

Строка `if ( ! defined( 'ABSPATH' ) ) { exit; }` защищает файл от прямого открытия через браузер.

Плагин активирован через **Плагины → Установленные плагины → Активировать**.

<img width="468" height="47" alt="image" src="https://github.com/user-attachments/assets/162af0c2-febb-42fe-a53e-b1353c399ae5" />

---

## Шаг 3. Регистрация Custom Post Type (CPT)

Добавлена функция регистрации CPT «Заметки» с помощью `register_post_type()`:

```php
function usm_register_notes_cpt() {
    $labels = array(
        'name'               => 'Заметки',
        'singular_name'      => 'Заметка',
        'menu_name'          => 'Заметки',
        'add_new'            => 'Добавить заметку',
        'add_new_item'       => 'Новая заметка',
        'edit_item'          => 'Редактировать заметку',
        'view_item'          => 'Просмотреть заметку',
        'all_items'          => 'Все заметки',
        'search_items'       => 'Найти заметку',
        'not_found'          => 'Заметки не найдены',
        'not_found_in_trash' => 'В корзине заметок нет',
    );
    $args = array(
        'labels'       => $labels,
        'public'       => true,
        'has_archive'  => true,
        'rewrite'      => array( 'slug' => 'notes' ),
        'supports'     => array( 'title', 'editor', 'author', 'thumbnail' ),
        'menu_icon'    => 'dashicons-edit-page',
        'show_in_rest' => true,
    );
    register_post_type( 'usm_note', $args );
}
add_action( 'init', 'usm_register_notes_cpt' );
```

**Параметры CPT:**
- `public => true` — тип виден и в админке, и на сайте
- `has_archive => true` — создаётся архивная страница `/notes/`
- `supports` — включены: заголовок, редактор, автор, миниатюра
- `menu_icon` — иконка в меню админки из библиотеки Dashicons
- Хук `init` — регистрация CPT при каждой загрузке WordPress

После сохранения в левом меню админки появился раздел **«Заметки»**.

<img width="468" height="107" alt="image" src="https://github.com/user-attachments/assets/5eebc58f-c33f-45d2-9e24-65948996537c" />

---

## Шаг 4. Регистрация пользовательской таксономии

Добавлена функция регистрации таксономии «Приоритет» с помощью `register_taxonomy()`:

```php
function usm_register_priority_taxonomy() {
    $labels = array(
        'name'          => 'Приоритеты',
        'singular_name' => 'Приоритет',
        'menu_name'     => 'Приоритеты',
        'all_items'     => 'Все приоритеты',
        'edit_item'     => 'Редактировать приоритет',
        'add_new_item'  => 'Добавить приоритет',
        'new_item_name' => 'Новый приоритет',
        'search_items'  => 'Найти приоритет',
        'not_found'     => 'Приоритеты не найдены',
    );
    $args = array(
        'labels'            => $labels,
        'hierarchical'      => true,
        'public'            => true,
        'rewrite'           => array( 'slug' => 'priority' ),
        'show_in_rest'      => true,
        'show_admin_column' => true,
    );
    register_taxonomy( 'usm_priority', 'usm_note', $args );
}
add_action( 'init', 'usm_register_priority_taxonomy' );
```

**Параметры таксономии:**
- `hierarchical => true` — работает как рубрики (иерархически)
- `public => true` — видна на сайте
- `show_admin_column => true` — колонка «Приоритет» в списке заметок
- Таксономия привязана к CPT `usm_note`

Через **Заметки → Приоритеты** добавлены три термина:
- `High` (ярлык: `high`)
- `Medium` (ярлык: `medium`)
- `Low` (ярлык: `low`)

<img width="167" height="141" alt="image" src="https://github.com/user-attachments/assets/e0a7a1bb-a489-4939-9f2f-1df556656b61" />

**Приоритеты:**

<img width="468" height="520" alt="image" src="https://github.com/user-attachments/assets/9ca01ef2-2ac5-49cf-a33b-3e3f877bae7e" />

**Результат:**

<img width="468" height="201" alt="image" src="https://github.com/user-attachments/assets/87686c1b-e1f9-4552-bd60-863c9ba9002e" />

---

## Шаг 5. Добавление метабокса для даты напоминания

### 5.1 Регистрация метабокса

```php
function usm_add_due_date_metabox() {
    add_meta_box(
        'usm_due_date',
        'Due Date',
        'usm_due_date_render',
        'usm_note',
        'side',
        'high'
    );
}
add_action( 'add_meta_boxes', 'usm_add_due_date_metabox' );
```

### 5.2 HTML внутри метабокса

Добавлено поле `input type="date"` с атрибутом `min` (минимальная дата — сегодня), что запрещает выбор прошедших дат. Также добавлен nonce-токен для безопасности и сообщение об ошибке при неверной дате.

### 5.3 Сохранение даты

При сохранении записи выполняются проверки:
1. **Nonce** — проверка токена безопасности
2. **Автосохранение** — пропускаем автосохранение WordPress
3. **Права** — только пользователь с правом редактирования
4. **Тип записи** — только для `usm_note`
5. **Валидация даты** — дата не может быть в прошлом, иначе редирект с ошибкой

```php
update_post_meta( $post_id, '_usm_due_date', $due_date );
```

### 5.4 Колонка в списке заметок

Добавлена колонка «Due Date» в таблицу заметок в админке через фильтр `manage_usm_note_posts_columns`.

**Результат:** в редакторе заметки справа появился блок «Due Date» с полем выбора даты. При попытке ввести прошедшую дату браузер показывает ошибку «Минимальное значение должно быть [сегодня]».

**Редактор заметки с блоком Due Date:**

<img width="468" height="242" alt="image" src="https://github.com/user-attachments/assets/c49037b8-ee33-4b03-8751-adfd4d7e0643" />

**Блок Due Date:**

<img width="283" height="443" alt="image" src="https://github.com/user-attachments/assets/eaf04d24-e1d6-4526-ad1d-f7cb9474edcd" />

**Валидация — ошибка при вводе прошедшей даты:**

<img width="314" height="196" alt="image" src="https://github.com/user-attachments/assets/8821da49-edd3-4335-881d-36edf5964f9e" />

**Список заметок с колонкой Due Date:**

<img width="468" height="129" alt="image" src="https://github.com/user-attachments/assets/5f69a121-003d-44cf-92ab-5d227ce013e0" />

---

## Шаг 6. Создание шорткода для отображения заметок

Создан шорткод `[usm_notes]` с двумя необязательными параметрами:
- `priority` — фильтр по приоритету (`high`, `medium`, `low`)
- `before_date` — фильтр по дате напоминания (`YYYY-MM-DD`)

```php
function usm_notes_shortcode( $atts ) {
    $atts = shortcode_atts(
        array(
            'priority'    => '',
            'before_date' => '',
        ),
        $atts,
        'usm_notes'
    );
    // ... WP_Query с фильтрами по таксономии и метаполю
}
add_shortcode( 'usm_notes', 'usm_notes_shortcode' );
```

**Логика работы:**
- Если `priority` не указан — показываются все приоритеты
- Если `before_date` не указана — показываются все даты
- Если заметок нет — выводится сообщение «Нет заметок с заданными параметрами»
- Заметки сортируются по дате напоминания (ближайшие первыми)

Добавлены CSS-стили в файл `assets/style.css` — карточки заметок оформлены в розово-персиково-золотых тонах в стиле темы Firebird. Цвет левой полосы карточки меняется в зависимости от приоритета: красный (High), оранжевый (Medium), зелёный (Low).

---

## Шаг 7. Тестирование плагина

### 7.1 Созданные заметки

Добавлено 6 заметок с разными приоритетами и датами.

**Создание новой заметки с указанием приоритета и Due Date:**

<img width="468" height="249" alt="image" src="https://github.com/user-attachments/assets/43f34894-f935-4231-9a27-73384fc0354c" />

**Список готовых шести заметок:**

<img width="468" height="199" alt="image" src="https://github.com/user-attachments/assets/98ea6c0e-ef72-405e-be02-b68300b5f9f0" />

### 7.2 Страница «All Notes»

Создана страница **All Notes** (`/all-notes/`) с тремя шорткодами:

<img width="468" height="210" alt="image" src="https://github.com/user-attachments/assets/e87e368d-53bf-4858-ac6a-fa5c56546164" />

**`[usm_notes]`** — отображает все заметки  
**`[usm_notes priority="high"]`** — только заметки с приоритетом High  
**`[usm_notes before_date="2026-04-30"]`** — заметки с датой до 30 апреля 2026

**Страница All Notes — все заметки:**

<img width="468" height="562" alt="image" src="https://github.com/user-attachments/assets/61d570e3-0ec6-4f56-a2b7-23dbc7329a67" />

**Страница All Notes — только High:**

<img width="468" height="173" alt="image" src="https://github.com/user-attachments/assets/2ee04542-d9a3-4494-8762-e97ce19a8046" />

**Страница All Notes — до 30 апреля:**

<img width="468" height="487" alt="image" src="https://github.com/user-attachments/assets/bc815d7c-0d58-4486-83c2-f985c8fe72fa" />

---

## Структура файлов плагина

```
usm-notes/
├── usm-notes.php      ← главный файл плагина
└── assets/
    └── style.css      ← стили для фронтенда
```

---

## Контрольные вопросы

### 1. Чем пользовательская таксономия отличается от метаполя?

**Таксономия** — это способ группировать записи по заранее заданным категориям. Термины таксономии создаются один раз и назначаются множеству записей. WordPress автоматически создаёт архивные страницы для каждого термина (например, `/priority/high/`), поддерживает фильтрацию и отображение в виде облака меток или списка рубрик.

**Метаполе** — это произвольные данные, уникальные для каждой конкретной записи. Они не создают архивных страниц и не предполагают выбор из готового списка.

**Когда выбрать таксономию:**  
Когда значения повторяются у многих записей и их количество ограничено. Например: приоритет задачи (High/Medium/Low), жанр книги, рубрика статьи, тег товара.

**Когда выбрать метаполе:**  
Когда данные уникальны для каждой записи и не являются категорией. Например: дата напоминания, цена товара, номер телефона, GPS-координаты.

В данной лабораторной работе **приоритет** реализован как таксономия (три фиксированных значения, повторяются у разных заметок), а **дата напоминания** — как метаполе (уникальная для каждой заметки).

---

### 2. Зачем нужен nonce при сохранении метаполей?

**Nonce** (Number Used Once) — это одноразовый токен безопасности, который WordPress генерирует для каждой формы.

**Проблема без nonce:** злоумышленник может создать поддельную форму на стороннем сайте и заставить браузер авторизованного администратора отправить запрос на сохранение данных в WordPress. Это называется CSRF-атака (Cross-Site Request Forgery).

**Как работает защита:**
1. При отрисовке формы WordPress генерирует токен: `wp_nonce_field('usm_save_due_date', 'usm_due_date_nonce')`
2. Токен скрыто вставляется в форму
3. При сохранении проверяем токен: `wp_verify_nonce($_POST['usm_due_date_nonce'], 'usm_save_due_date')`
4. Если токен не совпадает — прерываем выполнение

**Что произойдёт без проверки nonce:**  
Любой сторонний сайт сможет от имени авторизованного администратора отправлять запросы и изменять метаданные записей в базе данных.

---

### 3. Важные аргументы register_post_type() и register_taxonomy()

**1. `public => true`**  
Делает тип записей видимым одновременно в админке и на сайте. Если установить `false` — CPT будет существовать только внутри кода, пользователи не смогут просматривать записи на сайте. Это критически важно для любого публичного раздела.

**2. `has_archive => true`**  
Создаёт архивную страницу со списком всех записей (например, `/notes/`). Без этого аргумента у CPT не будет отдельной страницы на сайте — пользователи смогут открывать только отдельные записи, но не видеть их список. Важно для навигации и UX.

**3. `rewrite => array('slug' => '...')`**  
Задаёт красивый человекочитаемый URL для записей и архива. Без этого WordPress использует технический URL вида `?post_type=usm_note`, что неудобно для пользователей и плохо для SEO.

**4. `show_admin_column => true`** (для таксономий)  
Добавляет колонку таксономии в список записей в админке. Без этого администратор не видит приоритет заметки в общем списке и вынужден открывать каждую запись по отдельности. Важно для удобства работы в админ-панели.
