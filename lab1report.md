# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** Бондарук Владислав

**Група:** ІПЗ-31

**Обраний рівень складності:** 1

## Виконання завдань

### Список таблиць

```sql
-- Запит для отримання списку таблиць
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

Результат: У базі даних створено основні таблиці: categories, customers, employees, order_items, orders, products, regions, suppliers.

Скріншот

<img width="1542" height="818" alt="image" src="https://github.com/user-attachments/assets/607731e3-a62c-45d4-b278-420b31398a33" />

### 1.1. Отримати всі записи з таблиці customers

```sql
SELECT * FROM customers;
```

Результат: Отримано 15 записів клієнтів, включаючи як фізичних осіб, так і юридичні особи з різних міст України.

Скріншот

<img width="1540" height="761" alt="image" src="https://github.com/user-attachments/assets/58893011-32af-4499-92c9-f9bddb629685" />

### 1.2. Вивести тільки назви товарів і їхні ціни

```sql
SELECT product_name, unit_price FROM products;
```

Результат: Виведено лише два стовпці: назву та ціну кожного товару.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/450aae7e-0b4f-4730-b603-98012c57c49b" />

### 1.3. Показати контактні дані всіх співробітників

```sql
SELECT first_name, last_name, phone, email FROM employees;
```

Результат: Виведено ім'я, прізвище, телефон та email усіх співробітників.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/2aba3c66-9595-49df-a667-554af9339a98" />

### 2.1. Знайти всіх клієнтів з міста Київ

```sql
SELECT * FROM customers WHERE city = 'Київ';
```

Результат: Умова `city = 'Київ'` залишила в результаті лише клієнтів із Києва.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/24eaa82e-2d2d-42b0-8090-3c1bec0a8b66" />

### 2.2. Вивести товари, які коштують більше 25000 грн

```sql
SELECT product_name, unit_price FROM products WHERE unit_price > 25000;
```

Результат: Відібрано товари з ціною строго більшою за 25000 грн.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/a0dec7d7-6b39-42b1-9b34-400ff6f993e4" />

### 2.3. Показати всі замовлення зі статусом 'delivered'

```sql
SELECT * FROM orders WHERE order_status = 'delivered';
```

Результат: Виведено замовлення, у яких стовпець `order_status` має значення `delivered`.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/0163dd13-d14f-4913-af08-fc2089b43194" />

### 2.4. Знайти співробітників, які працюють у відділі продажів

```sql
SELECT * FROM employees WHERE title ILIKE '%продаж%';
```

Результат: Знайдено співробітників, у посаді (стовпець `title`) яких міститься слово «продаж». `ILIKE` ігнорує регістр літер.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/be33c0db-b8aa-4821-8b8c-0a4d3f370ba7" />

### 3.1. Відсортувати товари за зростанням ціни

```sql
SELECT * FROM products ORDER BY unit_price ASC;
```

Результат: Товари виведено від найдешевшого до найдорожчого.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/c29460a5-1d85-4ccc-a0d3-0cf98ae2874a" />

### 3.2. Показати клієнтів в алфавітному порядку за іменем контактної особи

```sql
SELECT * FROM customers ORDER BY contact_name;
```

Результат: Клієнтів відсортовано за алфавітом за іменем контактної особи.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/e8f7f5f6-7422-45cf-9fea-8b83b562c493" />

### 3.3. Вивести замовлення від найновіших до найстаріших

```sql
SELECT * FROM orders ORDER BY order_date DESC;
```

Результат: Замовлення відсортовано за датою за спаданням, спочатку найновіші.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/e28603b6-d7cb-46c9-87ad-2964034b20c3" />

### 4.1. Показати перші 10 найдорожчих товарів

```sql
SELECT product_name, unit_price FROM products ORDER BY unit_price DESC LIMIT 10;
```

Результат: Товари відсортовано за ціною за спаданням, `LIMIT 10` залишив перші десять.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/c808157b-98a6-4f00-85b1-1feebcd9b350" />

### 4.2. Вивести 5 останніх замовлень (за датою)

```sql
SELECT * FROM orders ORDER BY order_date DESC LIMIT 5;
```

Результат: Виведено п'ять найновіших замовлень.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/90064b55-15fd-4e59-bdce-5c5f94df165e" />

### 4.3. Отримати перших 8 клієнтів в алфавітному порядку

```sql
SELECT * FROM customers ORDER BY contact_name LIMIT 8;
```

Результат: Виведено перших вісім клієнтів за алфавітом.

Скріншот

<img width="1545" height="760" alt="image" src="https://github.com/user-attachments/assets/ebdcf23a-6e90-4352-8f27-d69dd98b9c82" />

## Висновки

**Самооцінка**: 3

**Обгрунтування**: Виконано всі завдання рівня 1: базові запити SELECT, умови WHERE, сортування ORDER BY та обмеження LIMIT. Запити виконуються без помилок і повертають очікувані результати.
