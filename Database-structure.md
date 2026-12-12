# База данных
Room-база srs.db, версия схемы 3, 19 таблиц. Определена в data/db/SrsDatabase.kt, JSON-схема экспортируется при каждой сборке.
1. Краткое описание правил

Тема | Правило
-- | --
ID основных сущностей | UUIDv7, хранится как 16-байтовый BLOB. В приложении это строки; toDbId() / toDomainId() преобразуют между ними. Пустая строка означает «ID ещё нет».
ID справочников | Небольшие INTEGER-константы (см. entity/lookups/constants), значения вставляются скриптом начального заполнения.
Время | Целое число, миллисекунды
usn | INTEGER, номер последовательности обновлений, зарезервирован для синхронизации. -1 (Usn.PENDING) = ещё не синхронизировано.
Логические значения | INTEGER 0/1. Kotlin Double — это REAL, String — TEXT.
? после типа | столбец nullable.

2. Описание структуры БД

Сущность колода — Deck — в одной колоде находится несколько заметок Note, для каждой заметки создаются карточки (передняя и задняя сторона) Card. Это основные сущности, им соответствуют таблицы decks, notes, cards. Поддерживается таблица надгробий graves, а также логов повторения revlog.

Поле | Тип | Описание
-- | -- | --
deck_id | BLOB PK |  
deck_name | TEXT | индексируется
created, modified | INTEGER |  
usn | INTEGER |  
deck_type_id | INTEGER FK | → deck_types
configuration | TEXT | JSON: языковой тег, режим изучения, дневные лимиты, параметры ease и интервалов, шаги обучения, флаги IPA/TTS

Заметки

Поле | Тип | Описание
-- | -- | --
note_id | BLOB PK |  
note_type_id | INTEGER FK | → note_types (Basic или Language)
deck_id | BLOB FK | → decks, каскадное удаление
fields | TEXT | значения полей, объединённые символом U+001F: Front, Back, (IPA)
created, modified | INTEGER |  
usn | INTEGER |  

Карточки

Поле | Тип | Описание
-- | -- | --
card_id | BLOB PK |  
note_id | BLOB FK | → notes, каскадное удаление; уникально вместе с ordinal
ordinal | INTEGER | 0 прямая, 1 обратная
usn, modified | INTEGER |  
last_review_at | INTEGER? | время последнего ответа
status_id | INTEGER FK | → statuses (NEW / LEARNING / REPETITION / RELEARNING)
queue_id | INTEGER FK | → queues
due | INTEGER? | когда показывать следующей; NULL для новых карточек
reps | INTEGER | всего повторений
lapses | INTEGER | сколько раз забыта
factor | REAL | коэффициент ease
learning_step | INTEGER | индекс в шагах обучения колоды (по умолчанию 0)
scheduler_data | TEXT? | дополнительное состояние планировщика, непрозрачно для БД

review_log — история каждого ответа (используется для статистики и отмены).

Поле | Тип | Описание
-- | -- | --
revlog_id | BLOB PK |  
card_id | BLOB? FK | → cards, SET NULL при удалении
usn | INTEGER |  
time_delay | INTEGER | сколько длился ответ, мс
review_date | INTEGER | когда был дан ответ
review_type_id | INTEGER FK | → review_types
answer_type_id | INTEGER FK | → answer_types (AGAIN / HARD / GOOD / EASY)
review_data | TEXT? | снимок scheduler_data на момент ответа

