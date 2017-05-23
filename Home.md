Содержание
=================
* [Цель создания](#Цель-создания)
* [Преимущества](#Преимущества)
* [Недостатки](#Недостатки)
* [Встроенные константы](#Встроенные-константы)
   * [Операции сравнения WHERE](#Операции-сравнения-where)
   * [Направления для JOIN](#Направления-для-join)
   * [Типы JOIN](#Типы-join)
   * [Направления сортировки](#Направления-сортировки)
* [Типы данных в запросах](#Типы-данных-в-запросах)
* [Методы и интерфейсы](#Методы-и-интерфейсы)
   * [Интерфейс StringFilter](#Интерфейс-stringfilter)
   * [Методы класса IQL](#Методы-класса-iql)
* [Примеры использования](#Примеры-использования)
   * [Простая выборка](#Простая-выборка)
   * [Условия](#Условия)
   * [Выборка определенных полей](#Выборка-определенных-полей)
   * [Объединение таблиц](#Объединение-таблиц)
   * [Еще один пример простой выборки из двух таблиц](#Еще-один-пример-простой-выборки-из-двух-таблиц)
   * [Выборка из нескольких таблиц с LIMIT, GROUP BY и ORDER BY](#Выборка-из-нескольких-таблиц-с-limit-group-by-и-order-by)
   * [Создание таблиц](#Создание-таблиц)
   * [Вставка данных](#Вставка-данных)
   * [Обновление данных](#Обновление-данных)
   * [Операция UPSERT](#Операция-upsert)
   * [Удаление данных](#Удаление-данных)
   * [Дополнительная фильтрация строк перед вставкой](#Дополнительная-фильтрация-строк-перед-вставкой)
  
## **Цель создания**
Класс IQL был разработан для сокращения времени составления простых SQL запросов и минимизации риска ошибок синтаксиса. Проект не ставит своей целью конкуренцию с ORM, так как это другой подход, или с такими проектами как JOOQ.

## **Преимущества**

*  Исключение синтаксических ошибок при составлении запроса
*  Упрощение многострочной вставки данных - не нужно конкатенировать запросы - достаточно просто вызывать метод insert() для каждой новой строки
*  Генерация исключения, если DELETE или UPDATE выполняются без WHERE
*  Операция UPSERT, которая вставит, либо обновит запись если указан WHERE
*  Возможность дополнительной обработки строк перед вставкой (при помощи специального функционального интерфейса)
*  Автоматический парсинг даты из числа int, из строки String, либо из объекта Date
*  Порядок команд не имеет значения, например GROUP BY можно указать после LIMIT, WHERE после ORDER BY, а JOIN перед SELECT
*  Упрощение работы с входными данными - не нужно использовать методы setString(), setInt() и другие методы ввода данных из PreparedStatment, достаточно просто ввести соотвествующие переменные
*  Подстветка синтаксиса при использовании IDE (чего, обычно, лишена прямая запись SQL-запросов)
*  Каждый запрос имеет похожую структуру и начинается с ввода таблиц, например для запроса SELECT сначала добавляются необходимые таблицы методом addTable(), тоже самое нужно сделать и для запросов UPDATE, INSERT, DELETE
*  Может вернуть сгенерированный SQL-код, в отличие от PreparedStatement
*  Запросы вставки и обновления данных имеют схожую структуру, в отличие от SQL, где работа с операторами INSERT и UPDATE полностью отличается

## **Недостатки**
* Подходит преимущественно для CRUD без сложной логики
* Поддерживает не все типы данных
* Нельзя в одном запросе использовать функции и обычный выбор полей (будет исправлено)

## **Встроенные константы**

### **Операции сравнения WHERE:**
<table>
<tr><td>EQUAL</td><td>"="</td></tr>
<tr><td>NOT_EQUAL</td><td>"!="</td></tr>
<tr><td>MORE</td><td>">"</td></tr>
<tr><td>MORENEQUAL</td><td>">="</td></tr>
<tr><td>LESSNEQUAL</td><td>"<="</td></tr>
<tr><td>LESS</td><td>"<"</td></tr>
<tr><td>ISNULL</td><td>"isnull"</td></tr>
<tr><td>ISNTNULL</td><td>"isntnull"</td></tr>
<tr><td>LIKE</td><td>"like"</td></tr>
</table>

### **Направления для JOIN:**
<table>
<tr><td>JOIN_FULL </td><td> "full"</td></tr>
<tr><td>JOIN_LEFT </td><td> "left"</td></tr> 
<tr><td>JOIN_RIGHT </td><td> "right"</td></tr>
</table>

### **Типы JOIN:**
<table>
<tr><td>JOIN_OUTER </td><td> "outer"</td></tr>
<tr><td>JOIN_INNER </td><td> "inner"</td></tr>
</table>

### **Направления сортировки:**
<table>
<tr><td> ASC </td><td> "asc"</td></tr>
<tr><td> DESC </td><td> "desc"</td></tr>
</table>

## **Типы данных в запросах**

<table width="1375" cellspacing="0" cellpadding="7"><colgroup><col width="69"> <col width="215"> <col width="1047"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

**Тип IQL**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

**Тип при создании таблицы**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

**Тип при вставке в запрос**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%s

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

VARCHAR(255)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

String, дополнительно обрабатываемый перед вставкой при помощи функционального интерфейса StringFilter, заданного статическим методом setStringFilte()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%v

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

VARCHAR(255)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

String без дополнительной обработки (Только экранирование символа одинарной кавычки)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%t

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

TEXT

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

String, с дополнительной обработкой перед вставкой при помощи функционального интерфейса StringFilter, указанного статическим методом setTextFilter()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%i

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

INTEGER

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

int, без дополнительных обработок

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%d

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

INTEGER

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

int, Date, либо String. В последнем случае String будет обработан при помощи SimpleDateFormat и форматирующей строки, заданной статическим методом setDateFormat()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%f

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

FLOAT

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

float, либо String

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

%b

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

BOOL

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

boolean, либо String

</td>

</tr>

</tbody>

</table>

## **Методы и интерфейсы**

### **Интерфейс StringFilter**

Это функциональный интерфейс, который служит для обработки строк. Его метод:

String filter(String in);

### **Методы класса IQL:**

<table width="1414" cellspacing="0" cellpadding="7"><colgroup><col width="745"> <col width="639"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

**Метод**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

**Описание**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

static void setStringFilter(StringFilter sf)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает дополнительную фильтрацию для строки типа %s перед вставкой в запрос

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

static void setTextFilter(StringFilter sf)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает дополнительную фильтрацию для строки типа %t перед вставкой в запрос

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

static voi setDateFormat(String format)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Формат парсинга даты, указываемый для SimpleDateFormat, который будет использован, если вставляемые данные типа %d имеют тип String. По умолчанию dd.MM.yyyy

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

void reset()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сбрасывает IQL в исходное состояние (Кроме соединения)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL setConnection(Connection con)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает соединение с БД

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL addTable(String... tables)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавление таблиц в запрос. Этот метод должен вызываться первым для всех запросов, кроме createTable(). Если добавлена только одна таблица, то она автоматически будет установлена активной. [Когда это бывает нужно?](#Еще-один-пример-простой-выборки-из-двух-таблиц)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL setTable(int index)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает активную таблицу.
**index** - это порядковый номер таблицы, из addTable(), начинающийся с 1
Действует на select(), where(), whereId(), groupBy(), orderBy().

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL setInsertFields(String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для вставки данных. **Имена столбцов должны указываться с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL insert(Object... data)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет данные в столбцы, указанные методом setInsertFields(). Может вызываться многократно для вставки двух и более строк

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL setUpdateFields(String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для обновления данных. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL update(Object... data)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет данные в столбцы, указанные методом setUpdateFields();

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL setUpsertFields(String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для вставки, либо обновления данных. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL upsert(Object... data)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет, либо обновляет данные в столбцах, указанных методом setUpsertFields()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL delete(int id)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Удаляет запись с указанным id из таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL delete()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Удаляет запись из таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL createTable(String tableName, String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Создает таблицу **tableName** со столбцами **fields**. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL createTable(String tableName)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Создает таблицу **tableName**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL addField(String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавляет столбцы в создаваемую таблицу. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL addField(String field)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавляет столбец в создаваемую таблицу. **Имя столбца указывается с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL select(String... fields)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Производит выборку всех полей, если параметры не указаны, либо указанных полей из активной таблицы. Вместе с именем таблицы можно указать псевдоним через пробел, иначе псевдоним будет указан в виде **таблица_поле**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL selectRaw(String select)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Произвольный параметр для SELECT, например COUNT(*). Этот метод нельзя использовать вместе с select()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL openBracket()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Открытие скобки для WHERE

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL closeBracket()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Закрытие скобки для WHERE

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL where(String what, String operation, Object value)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Условие для WHERE, где:

**what** - столбец активной таблицы для которого указывается сравнение. **Имя столбца указывается с типом данных**

**operation** - операция сравнения (константа, либо ее литеральное значение

**value** - значение, с которым сравнивается столблец

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL where(String what, String operation)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Условие для WHERE, не требующее значение (для операций IQL.ISNULL и IQL.ISNTNULL)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL whereId(int value)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Условие сравнения id для активной таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL or()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Логическая операция OR, соединяющая условия. После использования сбрасывается в AND

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL and()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Логическая операция AND, соединяющая условия. Используется по-умолчанию

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL groupBy(String field, int tableIndex)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Группировка полученных данных по столбцу **field** таблицы под номером **tableIndex**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL groupBy(String field)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Группировка полученных данных по столбцу **field** активной таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL orderBy(String field, String type, int tableIndex)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка, где

**field** - имя столбца, по которому осуществляется сортировка

**type** - направление сортировки (константа, либо ее литеральное значение)

**tableIndex** - номер таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL orderBy(String field, int tableIndex)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка по полю **field** из таблицы под номером **tableIndex**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL orderBy(String field, String type)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка по полю **field** из активной таблицы в направлении **type**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL limit(int from, int to)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

LIMIT с **from** по **to**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL limit(int limit)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

LIMIT с **0** по **limit**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL join(int index1, String field1, int index2, String field2, String side, String type)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **field1** из таблицы под номером **index1** с полем **field2** из таблицы под номером **index2** с направлением **side** и типом **type**, где **side** принимает значение одной из констант **IQL.**_**JOIN_LEFT**_, **IQL.**_**JOIN_RIGHT**_, **IQL**_**.JOIN_FULL**_, а **type** - значения констант **IQL.**_**INNER**_, либо **IQL.**_**OUTER**_

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL join(int index1, String field1, int index2, String field2, String typeOrSide)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **field1** из таблицы под номером **index1** с полем **field2** из таблицы под номером **index2**, где **typeOrSide** принимает направление, либо тип объединения

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

IQL join(int index1, String field1, int index2, String field2)

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **field1** из таблицы под номером **index1** с полем **field2** из таблицы под номером **index2**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

PreparedStatement getStatement()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Получает объект типа PreparedStatement, содержащий сформированный запрос.

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

String getSQL()

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Получает сформированный запрос в виде текстовой строки. (Экранируется при помощи внутреннего фильтра - **может быть небезопасно**, поэтому лучше использовать только для отладки)

</td>

</tr>

</tbody>

</table>

## **Примеры использования**

### **Простая выборка:**

    Connection con = DriverManager.getConnection("url","login","password");

    IQL iql = new IQL(con);  
    iql.addTable("table1");  
    iql.select();  
    PreparedStatement st = iql.getStatement();

Этот же код можно записать следующим образом:

    PreparedStatement st = new IQL(con).addTable("table1").select().getStatement();

Этот код создаст объекст типа PreparedStatement с SQL кодом:

    SELECT * FROM table1

### **Условия:**

Простое условие:

    IQL iql = new IQL(con);  
    iql.addTable("table1");  
    iql.select();  
    iql.where("id %i", IQL.EQUAL, 11);  
    PreparedStatement st = iql.getStatement();

Сгенерированный код:

    SELECT * FROM table1 WHERE table1.id = 11

Сложное условие:

    IQL iql = new IQL(con);  
    iql.addTable("table1");  
    iql.select();  
    iql.where("id %i", IQL.EQUAL, 11);  
    iql.openBracket().  
        where("name %s", IQL.LIKE, "John%").
        or().
        where("name %s", IQL.LIKE, "Michael%").  
    closeBracket();  
    PreparedStatement st = iql.getStatement();

SQL:

    SELECT * FROM table1 WHERE table1.id = 11 AND (table1.name LIKE 'John%' OR table1.name LIKE 'Michael%')

### **Выборка определенных полей:**

    IQL iql = new IQL(con);  
    iql.addTable("table1");  
    iql.select("id", "name");  
    PreparedStatement st = iql.getStatement();  

Сгенерирует следующий SQL-код:

    SELECT table1.id AS table1_id, table1.name AS table1_name FROM table1

Как видно из примера - указание полей для метода select() приводит к указанию в запросе псевдонимов полей при помощи AS в виде _**имятаблицы_имяполя**_. Это сделано для того, чтобы имена столбцов не накладывались друг на друга при объединении таблиц. Для указания собственного псевдонима для поля его нужно ввести через пробел после самого имени поля:

    iql.select("id id", "name name");

Например:

    IQL iql = new IQL(con);  
    iql.addTable("table1");  
    iql.select("id id", "name username");  
    PreparedStatement st = iql.getStatement();

Приведет к созданию следующего кода:

    SELECT table1.id AS id, table1.name AS username FROM table1

### **Объединение таблиц:**

    IQL iql = new IQL(con);  
    iql.addTable("users", "messages");  
    iql.join(1, "id", 2, "user_id");  
    iql.setTable(1).select("id user_id", "login login");  
    iql.setTable(2).select("id message_id", "date", "text text");  
    PreparedStatement st = iql.getStatement();

Сгенерирует следующий код:

    SELECT
    users.id AS user_id,
    users.login AS login,
    messages.id AS message_id,
    messages.date AS messages_date,
    messages.text AS text
    FROM users
    JOIN messages ON users.id = messages.user_id

### **Еще один пример простой выборки из двух таблиц**
    IQL iql = new IQL(con);
    iql.addTable("domains").select("subdomain subdomain", "domain domain").where("domain %s", IQL.ISNTNULL);
    iql.addTable("orgs").select("org_name name", "org_address address").where("org_name %s", IQL.LIKE, "%организация%");
    iql.join(2, "id", 1, "org_id");
    String SQL = iql.getSQL();

Здесь следует особо отметить то, что метод addTable() установит активной добавленную таблицу в том случае, когда добавляется только одна, иначе активная таблица не меняется, что бывает полезно при указании выбираемых полей сразу после добавления таблицы, как видно в этом примере (iql.addTable().select().where())

Сгенерирует следующий код:

    SELECT 
    `domains`.`subdomain` AS `subdomain`, 
    `domains`.`domain` AS `domain`, 
    `orgs`.`org_name` AS `name`, 
    `orgs`.`org_address` AS `address` 
    FROM `orgs` 
    JOIN `domains` ON `orgs`.`id` = `domains`.`org_id` 
    WHERE 
    `domains`.`domain` IS NOT NULL AND 
    `orgs`.`org_name` LIKE '%организация%'


### **Выборка из нескольких таблиц с LIMIT, GROUP BY и ORDER BY**

    IQL iql = new IQL(con);  
    iql.addTable("users","organisation_user","organisations");
    iql.join(1, "id", 2, "user_id");
    iql.join(2, "organisation_id", 3, "id");  
    iql.setTable(1).select("login login").where("login %s", IQL.LIKE, "d0%");  
    iql.setTable(3).select("organisation_name orgname").where("type %i", "=", 1);  
    iql.groupBy("organisation_name", 3);  
    iql.orderBy("organisation_name", IQL.DESC, 3);  
    iql.limit(10);  
    PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

    SELECT
    users.login AS login,
    organisations.organisation_name AS orgname
    FROM users
    JOIN organisation_user ON users.id = organisation_user.user_id
    JOIN organisations ON organisation_user.organisation_id = organisations.id
    WHERE
    users.login LIKE 'd0%' AND
    organisations.type = 1
    GROUP BY organisations.organisation_name
    ORDER BY organisations.organisation_name DESC
    LIMIT 0, 10

### **Создание таблиц:**

Способ №1:

    PreparedStatement st = new IQL(con).createTable("mytable", "name %s", "date %d", "desc %t", "price %i").getStatement();

Способ №2:

    IQL iql = new IQL(con);  
    iql.createTable("mytable");  
    iql.addField("name %s", "date %d", "desc %t", "price %i");  
    PreparedStatement st = iql.getStatement();

Способ №3:

    IQL iql = new IQL(con);  
    iql.createTable("mytable");  
    iql.addField("name %s");  
    iql.addField("date %d");  
    iql.addField("desc %t");  
    iql.addField("price %i");  
    PreparedStatement st = iql.getStatement();

Приведет к генерации следующего SQL-кода:

    CREATE TABLE mytable(id INTEGER PRIMARY KEY AUTO_INCREMENT, name VARCHAR(255), date INTEGER, desc TEXT, price INTEGER)

### **Вставка данных:**

    IQL iql = new IQL(con);  
    iql.addTable("mytable");  
    iql.setInsertFields("name %s", "register_date %d", "level %i");  
    iql.insert("User1", "17.05.2017", 4);  
    iql.insert("User2", "12.03.2016", 5);  
    Statement st = iql.getStatement();

Сгенерирует следующий код:

    INSERT INTO mytable(name, register_date, level) VALUES ('User1', 1494968400, 4), ('User2', 1457730000, 5)

Следует отметить, что формат даты для %d, в случае получения объекта String для такого поля, по умолчанию установлен в dd.MM.yyyy

### **Обновление данных:**

    IQL iql = new IQL(con);  
    iql.addTable("organisations");  
    iql.setUpdateFields("name %s", "address %s");  
    iql.update("New orgname", "New address");  
    iql.whereId(112);  
    PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

    UPDATE organisations SET name = 'New orgname', address = 'New address' WHERE organisations.id = 112

Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()

### **Операция UPSERT**

Эта операция не является прямой SQL-операцией, а является всего лишь оберткой над UPDATE и INSERT

Например, переделанный вариант предыдущего примера:

    IQL iql = new IQL(con);  
    iql.addTable("organisations");  
    iql.setUpsertFields("name %s", "address %s");  
    iql.upsert("New orgname", "New address");  
    iql.whereId(112);  
    PreparedStatement ps = iql.getStatement();

сгенерирует тот же код:

    UPDATE organisations SET name = 'New orgname', address = 'New address' WHERE organisations.id = 112

Однако, если не произведено вызова метода where(), либо whereId(), например:

    IQL iql = new IQL(con);  
    iql.addTable("organisations");  
    iql.setUpsertFields("name %s", "address %s");  
    iql.upsert("New orgname", "New address");  
    PreparedStatement ps = iql.getStatement();

То будет сгенерирован SQL код для вставки данных:

    INSERT INTO organisations(name, address) VALUES ('New orgname', 'New address')

### **Удаление данных**

Удаление по id:

    IQL iql = new IQL(con);  
    iql.addTable("users");  
    iql.delete(12);  
    PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

    DELETE FROM users WHERE users.id = 12

Удаление по произвольному полю:

    IQL iql = new IQL(con);  
    iql.addTable("users");  
    iql.delete();  
    iql.where("login_date %d", IQL.LESS, "18.05.2015");  
    PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

    DELETE FROM users WHERE users.login_date < 1431896400

Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()

### **Дополнительная фильтрация строк перед вставкой**
Для дополнительной обработки строк в классе IQL предусмотрен функциональный интерфейс StringFilter и статические методы класса IQL:
<table>
<tr><td> setStringFilter(StringFilter sf) </td><td> предназначен для фильтрации строк типа %s перед вставкой </td></tr>
<tr><td> setTextFilter(StringFilter sf) </td><td> предназначен для фильтрации строк типа %t перед вставкой </td></tr>
</table>

Предположим, перед нами стоит задача заменить HTML-теги HTML-последовательностями, например, знак &lt; заменить на &amp;lt;
Для этого мы можем воспользоваться следующей конструкцией:

    IQL.setStringFilter( (s) -> s.replace("&","&amp;").replace("<", "&lt;").replace(">","&gt;") );

После чего все вставляемые в запрос строки типа %s будут обрабатываться этим способом:

    IQL iql = new IQL(con);
    iql.addTable("myvals");
    iql.setInsertFields("price %f", "name %s");
    iql.insert(3.22, "<h1>спички</h1>");
    String SQL = iql.getSQL();

Полученный SQL-код:

    INSERT INTO `myvals`(`price`, `name`) VALUES (3.22, '&lt;h1&gt;спички&lt;/h1&gt;')
