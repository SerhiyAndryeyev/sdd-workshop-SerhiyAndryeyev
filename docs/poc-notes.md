# Нотатки PoC, щоб зафіксувати доказ двох проб

Ці нотатки для аналітика і ментора. Вони фіксують, що змінилось у пробі і який вивід дали тести та прямий запит. Код проби в гілку не входить.

Дата перших нотаток: 2026-11-24. Дата повторної перевірки з командами: 2026-12-02.

## Лічильники

Старі нотатки називали різні числа. Нижче одне узгоджене значення.

- Проба 1 змінила 5 файлів: `ContactForm.tsx`, `validateContactData.ts`, `errors.ts`, `en.json`, `uk.json`.
- Проба 2 додала шостий файл: `validation.ts`.
- Разом правила форми живуть у 6 файлах.
- Старий запис «7 файлів» брав `git diff --stat` і додавав `package.json`. Цей файл не є правилом форми.
- Повтор 2026-12-02 дав `git diff --stat`: 6 files changed. `package.json` не змінювався.

Тести після обох проб:

- Файл `validateContactData.test.ts`: 14 тестів. Пройшло 12. Впало 2.
- Файл `ContactForm.test.tsx`: 7 тестів. Пройшло 5. Впало 2.
- Разом: 21 тест. Пройшло 17. Впало 4.

Старий підсумок казав «3 червоні сценарії». Він пропускав четвертий тест форми. Проба 2 ще раз записала тест телефону. Це повтор, а не новий тест. Унікальних червоних тестів — 4.

## Проба 1: обов'язковий телефон

### Очікувані файли

Я очікував змінити 5 файлів.

- `ContactForm.tsx` — прибрати дозвіл порожнього телефону. Додати текст помилки для порожнього поля.
- `validateContactData.ts` — відхиляти відсутній або порожній телефон.
- `errors.ts` — текст `Phone number is required.`
- `en.json` і `uk.json` — зірочка в мітці телефону і ключ `phoneNumberRequired`.

Я не чіпав у першій ітерації маску телефону, шаблон листа і файл довжин.

Що змінив: ті самі 5 файлів. Телефон став обов’язковим на формі і на сервері. Мітка англійською: `Phone number *`.

Що побачив у браузері 2026-11-24: на `/en/contacts` біля поля стоїть `Phone number *`. Без телефону форма не пішла. Під полем був текст `This field is required`. Вікна подяки не було. Скріншота того дня немає. Повтор 2026-12-02 браузер для цієї проби не відкривав. Доказ сервера нижче — прямий запит.

## Проба 2: мінімальна довжина повідомлення

Я очікував 4 місця: константа сервера, форма, `en.json`, `uk.json`.

Що змінив: мінімум став 5 у `validation.ts`, у формі і в двох перекладах.

Правило мінімальної довжини повідомлення живе у формі на екрані, на сервері, у тестах і в перекладах.

Що побачив у браузері 2026-11-24: текст `123456` (6 символів) форма прийняла. З’явилось вікно `ThAnK YoU` / `Your request has been sent`. Скріншота немає. Повторний доказ для 6 і 4 символів — прямий запит нижче.

## Команди і дослівний вивід (2026-12-02)

Код проби я зібрав знову, зняв вивід і повернув файли командою `git checkout`. У коміті коду проби немає.

### Тести сервера

Команда:

```text
npx.cmd jest app/lib/utils/validateContactData.test.ts --no-coverage
```

Дослівний підсумок:

```text
FAIL app/lib/utils/validateContactData.test.ts
  ● validateContactData › should return no errors for valid input
    - Expected  - 1
    + Received  + 3
    - Array []
    + Array [
    +   "Phone number is required.",
    + ]

  ● validateContactData › should return error if message is too short
    Expected value: "Message must be a string between 5 and 1000 characters."
    Received array: ["Phone number is required."]

Test Suites: 1 failed, 1 total
Tests:       2 failed, 12 passed, 14 total
```

Перший тест шле дані без телефону. Сервер тепер вимагає телефон.

Другий тест шле текст `Too short` (9 символів) і не шле телефон. Мінімум 5 вже приймає 9 символів. Тому помилки довжини немає. У відповіді лишається лише вимога телефону. Старий запис називав цей другий текст «четвертим». Це друга причина в тому самому тесті, не окремий тест.

### Тести форми

Команда:

```text
npx.cmd jest app/shared/components/forms/contact-form/ContactForm.test.tsx --no-coverage --forceExit
```

Дослівний підсумок:

```text
FAIL app/shared/components/forms/contact-form/ContactForm.test.tsx
  √ should contain four text inputs including a multiline message field
  √ should render a checkbox with privacy policy link
  √ should render a submit button
  × should show errors when incorrect inputs
  × should call onSubmit callback when submit button is clicked
  √ should normalize when mask chars already present
  √ should NOT call onSubmit when phone number is incomplete but not empty

  ● should show errors when incorrect inputs
    Unable to find an element with the text: Напишіть кілька слів у повідомленні.

  ● should call onSubmit callback when submit button is clicked
    Expected number of calls: 1
    Received number of calls: 0

Tests:       2 failed, 5 passed, 7 total
```

Тест відправки не заповнює телефон. Форма не викликає відправку. Це червоний тест форми, не доказ тексту сервера.

Тест помилок пише в повідомлення слово `Привіт` (6 символів). Після мінімуму 5 помилка довжини не з’являється.

Після повернення коду той самий тест проходить. Команда і підсумок:

```text
npx.cmd jest app/shared/components/forms/contact-form/ContactForm.test.tsx -t "should show errors" --no-coverage --forceExit

PASS app/shared/components/forms/contact-form/ContactForm.test.tsx
Tests:       6 skipped, 1 passed, 7 total
```

Отже четвертий червоний тест з’являється лише разом із мінімумом 5. На коді гілки без проби він зелений.

### Прямий запит до сервера

Сервер: `npm.cmd run dev`. Адреса: `http://localhost:3000`. Дата: 2026-12-02.

Запит без телефону на `/api/collaboration`:

```text
POST /api/collaboration
{"name":"John","email":"john@example.com","message":"This is a valid message."}
STATUS 400
{"success":false,"errors":["Phone number is required."]}
```

Порожній телефон на `/api/collaboration`:

```text
STATUS 400
{"success":false,"errors":["Phone number is required."]}
```

Той самий запит без телефону на `/api/contact`:

```text
STATUS 400
{"success":false,"errors":["Phone number is required."]}
```

Валідний телефон і 6 символів повідомлення:

```text
POST /api/collaboration
{"name":"John","email":"john@example.com","phoneNumber":"+380441234567","message":"123456"}
STATUS 200
{"success":true,"data":{"name":"John","email":"john@example.com","phoneNumber":"+380441234567","message":"123456"},"message":"Your collaboration request was accepted in demo mode."}
```

4 символи повідомлення і валідний телефон:

```text
STATUS 400
{"success":false,"errors":["Message must be a string between 5 and 1000 characters."]}
```

Текст `Too short` (9 символів) і валідний телефон:

```text
STATUS 200
{"success":true,"data":{"name":"John","email":"john@example.com","phoneNumber":"+380441234567","message":"Too short"},"message":"Your collaboration request was accepted in demo mode."}
```

Рядок про сервер у підсумку спирається на ці відповіді. Червоний тест не є цим доказом.

### Статистика файлів

```text
git diff --stat -- app i18n
 6 files changed, 20 insertions(+), 16 deletions(-)
```

Файли: `errors.ts`, `validation.ts`, `validateContactData.ts`, `ContactForm.tsx`, `en.json`, `uk.json`.
