## <font face="Arial, sans-serif">_**Преимущества**_

1.  Исключение синтаксических ошибок при составлении запроса

2.  Запросы INSERT и UPDATE в SQL, несмотря на схожесть операций, имеют абсолютно разный вид

3.  Упрощение работы с входными данными - не нужно использовать методы setString(), setInt() и другие методы ввода данных из PreparedStatment, достаточно просто ввести соотвествующие переменные

4.  Операция UPSERT, которая вставит, либо обновит запись если указан WHERE

5.  Генерация исключения, если DELETE или UPDATE выполняются без WHERE

6.  Возможность дополнительной обработки строк перед вставкой (при помощи специального функционального интерфейса)

7.  Подстветка синтаксиса при использовании IDE (чего, обычно, лишена прямая запись SQL-запросов)

8.  Автоматический парсинг даты из числа int, из строки String, либо из объекта Date

9.  Порядок команд не имеет значения, например GROUP BY можно указать после LIMIT, WHERE после ORDER BY, а JOIN перед SELECT

10.  Каждый запрос начинается с ввода таблиц, например для запроса SELECT сначала добавляются необходимые таблицы методом addTable(), тоже самое нужно сделать и для запросов UPDATE, INSERT, DELETE

11.  Может вернуть сгенерированный SQL-код, в отличие от PreparedStatement

12.  Упрощение многострочной вставки данных - не нужно конкатенировать запросы - достаточно просто вызывать метод insert() для каждой новой строки

## <font face="Arial, sans-serif">_**Встроенные константы**_

### <font face="Arial, sans-serif">**Операции сравнения WHERE:**

<font color="#660e7a">_**EQUAL** _= **"="**;  
<font color="#660e7a">_**NOT**__<font color="#660e7a">_**EQUAL**_<font color="#000000"> = **"!="**;  
<font color="#660e7a">_**MORE**_<font color="#000000"> = **">"**;  
<font color="#660e7a">_**MORENEQUAL**_<font color="#000000"> = **">="**;  
<font color="#660e7a">_**LESSNEQUAL**_<font color="#000000"> = **"<="**;  
<font color="#660e7a">_**LESS**_<font color="#000000"> = **"<"**;  
<font color="#660e7a">_**ISNULL**_<font color="#000000"> = **"isnull"**;  
<font color="#660e7a">_**ISNTNULL**_<font color="#000000"> = **"isntnull"**;  
<font color="#660e7a">_**LIKE**_<font color="#000000"> = **"like"**;  

<font face="Arial, sans-serif">**Направления для JOIN:**  
<font color="#660e7a">_**JOIN**_<font face="Arial, sans-serif">**_**<font color="#660e7a">_**FULL**_= **"full"**;  
<font color="#660e7a">_**JOIN**__<font color="#660e7a">_**LEFT**_<font color="#000000"> = **"left"**;  
<font color="#660e7a">_**JOIN**__<font color="#660e7a">_**RIGHT**_<font color="#000000"> = **"right"**;  

<font face="Arial, sans-serif">**Типы JOIN:**  
<font color="#660e7a">_**JOIN**_<font face="Arial, sans-serif">**_**<font color="#660e7a">_**OUTER**_= **"outer"**;  
<font color="#660e7a">_**JOIN**__<font color="#660e7a">_**INNER**_<font color="#000000"> = **"inner"**;  

<font face="Arial, sans-serif">**Направления сортировки:**  
<font color="#660e7a">_**ASC**_= **"asc"**;  
<font color="#660e7a">_**DESC**_<font color="#000000"> = **"desc"**;

## <font face="Arial, sans-serif">_**Типы данных в запросах**_

<table width="1375" cellspacing="0" cellpadding="7"><colgroup><col width="69"> <col width="215"> <col width="1047"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Arial, sans-serif">**Тип IQL**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Arial, sans-serif">**Тип при создании таблицы**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Arial, sans-serif">**Тип при вставке в запрос**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

**%s**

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

**%v**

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

**%t**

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

**%i**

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

**%d**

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

**%b**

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

## <font face="Arial, sans-serif">_**Методы и интерфейсы**_

### <font face="Arial, sans-serif">**Интерфейс StringFilter**

Это функциональный интерфейс, который служит для обработки строк. Его метод:

String filter(String in);

### <font face="Arial, sans-serif">**Методы:**

<table width="1414" cellspacing="0" cellpadding="7"><colgroup><col width="745"> <col width="639"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font face="Arial, sans-serif">**Метод**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Arial, sans-serif">**Описание**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

**static void** **setStringFilter(StringFilter sf)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает дополнительную фильтрацию для строки типа %s перед вставкой в запрос

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

**static void** **setTextFilter(StringFilter sf)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает дополнительную фильтрацию для строки типа %t перед вставкой в запрос

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

**static void** **setDateFormat(String format)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Формат парсинга даты, указываемый для SimpleDateFormat, который будет использован, если вставляемые данные типа %d имеют тип String. По умолчанию dd.MM.yyyy

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

**void** **reset()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сбрасывает IQL в исходное состояние (Кроме соединения)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL setConnection(Connection con)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает соединение с БД

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL addTable(String... tables)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавление таблиц в запрос. Этот метод должен вызываться первым для всех запросов, кроме createTable()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL setTable(int index)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает активную таблицу. Действует на select(), where(), whereId(), groupBy(), orderBy()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL setInsertRows(String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для вставки данных. **Имена столбцов должны указываться с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL insert(Object... data)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет данные в столбцы, указанные методом setInsertRows(). Может вызываться многократно для вставки двух и более строк

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL setUpdateRows(String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для обновления данных. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL update(Object... data)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет данные в столбцы, указанные методом setUpdateRows();

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL setUpsertRows(String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Устанавливает столбцы для вставки, либо обновления данных. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL upsert(Object... data)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Вставляет, либо обновляет данные в столбцах, указанных методом setUpsertRows()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL delete(****int** **id)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Удаляет запись с указанным id из таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL delete()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Удаляет запись из таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL createTable(String tableName, String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Создает таблицу **tableName** со столбцами **rows**. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL createTable(String tableName)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Создает таблицу **tableName**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL addRow(String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавляет столбцы в создаваемую таблицу. **Имена столбцов указываются с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL addRow(String row)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Добавляет столбец в создаваемую таблицу. **Имя столбца указывается с типом данных**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL select(String... rows)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Производит выборку всех полей, если параметры не указаны, либо указанных полей из активной таблицы. Вместе с именем таблицы можно указать псевдоним через пробел, иначе псевдоним будет указан в виде **таблица_поле**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL selectRaw(String select)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Произвольный параметр для SELECT, например COUNT(*). Этот метод нельзя использовать вместе с select()

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL openBracket()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Открытие скобки для WHERE

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL closeBracket()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Закрытие скобки для WHERE

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL where(String what, String operation, Object value)**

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

<font color="#000000">**IQL where(String what, String operation)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Условие для WHERE, не требующее значение (для операций IQL.ISNULL и IQL.ISNTNULL)

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL whereId(int value)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Условие сравнения id для активной таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL or()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Логическая операция OR, соединяющая условия. После использования сбрасывается в AND

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL and()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Логическая операция AND, соединяющая условия. Используется по-умолчанию

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL groupBy(String row, int tableIndex)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Группировка полученных данных по столбцу **row** таблицы под номером **tableIndex**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL groupBy(String row)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Группировка полученных данных по столбцу **row** активной таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL orderBy(String row, String type, int tableIndex)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка, где

**row** - имя столбца, по которому осуществляется сортировка

**type** - направление сортировки (константа, либо ее литеральное значение)

**tableIndex** - номер таблицы

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL orderBy(String row, int tableIndex)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка по полю **row** из таблицы под номером **tableIndex**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL orderBy(String row, String type)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Сортировка по полю **row** из активной таблицы в направлении **type**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL limit(int from, int to)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

LIMIT с **from** по **to**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL limit(int limit)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

LIMIT с **0** по **limit**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL join(int index1, String row1, int index2, String row2, String side, String type)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **row1** из таблицы под номером **index1** с полем **row2** из таблицы под номером **index2** с направлением **side** и типом **type**, где **side** принимает значение одной из констант **IQL.**<font color="#660e7a">_**JOIN_LEFT**_, **IQL.**<font color="#660e7a">_**JOIN_RIGHT**_, **IQL**<font color="#660e7a">_**.JOIN_FULL**_, а **type** - значения констант **IQL.**<font color="#660e7a">_**INNER**_, либо **IQL.**<font color="#660e7a">_**OUTER**_

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL join(int index1, String row1, int index2, String row2, String typeOrSide)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **row1** из таблицы под номером **index1** с полем **row2** из таблицы под номером **index2**, где **typeOrSide** принимает направление, либо тип объединения

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**IQL join(int index1, String row1, int index2, String row2)**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Объединение таблиц по полю **row1** из таблицы под номером **index1** с полем **row2** из таблицы под номером **index2**

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**PreparedStatement getStatement()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Получает объект типа PreparedStatement, содержащий сформированный запрос.

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000">**String getSQL()**

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

Получает сформированный запрос в виде текстовой строки. (Экранируется при помощи внутреннего фильтра - **может быть небезопасно**, поэтому лучше использовать только для отладки)

</td>

</tr>

</tbody>

</table>

## <font face="Arial, sans-serif">_**Примеры использования**_

### <font face="Arial, sans-serif">**Простая выборка:**

Connection con = DriverManager._getConnection_(**"url"**,**"login"**,**"password"**);

IQL iql = **new** IQL(con);  
iql.addTable(**"table1"**);  
iql.select();  
PreparedStatement st = iql.getStatement();

Этот же код можно записать следующим образом:

PreparedStatement st = **new** IQL(con).addTable(**"table1"**).select().getStatement();

Этот код создаст объекст типа PreparedStatement с SQL кодом:

SELECT * FROM \`table1\`

### <font face="Arial, sans-serif">**Условия:**

Простое условие:

IQL iql = **new** IQL(con);  
iql.addTable(**"table1"**);  
iql.select();  
iql.where(**"id %i"**, IQL.<font color="#660e7a">_**EQUAL**_, <font color="#0000ff">11);  
PreparedStatement st = iql.getStatement();

Сгенерированный код:

SELECT * FROM \`table1\` WHERE \`table1\`.\`id\` = <font color="#0000ff">11

Сложное условие:

IQL iql = **new** IQL(con);  
iql.addTable(**"table1"**);  
iql.select();  
iql.where(**"id %i"**, IQL.<font color="#660e7a">_**EQUAL**_, <font color="#0000ff">11);  
iql.openBracket().  
where(**"name %s"**, IQL.<font color="#660e7a">_**LIKE**_, **"John%"**).or().where(**"name %s"**, IQL.<font color="#660e7a">_**LIKE**_, **"Michael%"**).  
closeBracket();  
PreparedStatement st = iql.getStatement();

SQL:

SELECT * FROM \`table1\` WHERE \`table1\`.\`id\` = <font color="#0000ff">11 AND (\`table1\`.\`name\` LIKE **'John%'** OR \`table1\`.\`name\` LIKE **'Michael%'**)

### <font face="Arial, sans-serif">**Выборка определенных полей:**

IQL iql = **new** IQL(con);  
iql.addTable(**"table1"**);  
iql.select(**"id"**, **"name"**);  
PreparedStatement st = iql.getStatement();  

Сгенерирует следующий SQL-код:

SELECT \`table1\`.\`id\` AS \`table1_id\`, \`table1\`.\`name\` AS \`table1_name\` FROM \`table1\`

Как видно из примера - указание полей для метода select() приводит к указанию в запросе псевдонимов полей при помощи AS в виде _**имятаблицы_имяполя**_. Это сделано для того, чтобы имена столбцов не накладывались друг на друга при объединении таблиц. Для указания собственного псевдонима для поля его нужно ввести через пробел после самого имени поля:

iql.select(**"id id"**, **"name name"**);

Например:

IQL iql = **new** IQL(con);  
iql.addTable(**"table1"**);  
iql.select(**"id id"**, **"name username"**);  
PreparedStatement st = iql.getStatement();

Приведет к созданию следующего кода:

SELECT \`table1\`.\`id\` AS \`id\`, \`table1\`.\`name\` AS \`username\` FROM \`table1\`

### <font face="Arial, sans-serif">**Объединение таблиц:**

IQL iql = **new** IQL(con);  
iql.addTable(**"users"**, **"messages"**);  
iql.join(<font color="#0000ff">1, **"id"**, <font color="#0000ff">2, **"user_id"**);  
iql.setTable(<font color="#0000ff">1).select(**"id user_id"**, **"login login"**);  
iql.setTable(<font color="#0000ff">2).select(**"id message_id"**, **"date"**, **"text text"**);  
PreparedStatement st = iql.getStatement();

Сгенерирует следующий код:

SELECT

\`users\`.\`id\` AS \`user_id\`,

\`users\`.\`login\` AS \`login\`,

\`messages\`.\`id\` AS \`message_id\`,

\`messages\`.\`date\` AS \`messages_date\`,

\`messages\`.\`text\` AS \`text\`

FROM \`users\`

JOIN \`messages\` ON \`users\`.\`id\` = \`messages\`.\`user_id\`

### <font face="Arial, sans-serif">**Выборка из нескольких таблиц с LIMIT, GROUP BY и ORDER BY**

IQL iql = **new** IQL(con);  
iql.addTable(**"users"**,**"organisation_user"**,**"organisations"**);  
//Номера таблиц 1 2 3  
iql.join(<font color="#0000ff">1, **"id"**, <font color="#0000ff">2, **"user_id"**);  
iql.join(<font color="#0000ff">2, **"organisation_id"**, <font color="#0000ff">3, **"id"**);  
iql.setTable(<font color="#0000ff">1).select(**"login login"**).where(**"login %s"**, IQL.<font color="#660e7a">_**LIKE**_, **"d0%"**);  
iql.setTable(<font color="#0000ff">3).select(**"organisation_name orgname"**).where(**"type %i"**, **"="**, <font color="#0000ff">1);  
iql.groupBy(**"organisation_name"**, <font color="#0000ff">3);  
iql.orderBy(**"organisation_name"**, IQL.<font color="#660e7a">_**DESC**_, <font color="#0000ff">3);  
iql.limit(<font color="#0000ff">10);  
PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

SELECT

\`users\`.\`login\` AS \`login\`,

\`organisations\`.\`organisation_name\` AS \`orgname\`

FROM \`users\`

JOIN \`organisation_user\` ON \`users\`.\`id\` = \`organisation_user\`.\`user_id\`

JOIN \`organisations\` ON \`organisation_user\`.\`organisation_id\` = \`organisations\`.\`id\`

WHERE

\`users\`.\`login\` LIKE 'd0%' AND

\`organisations\`.\`type\` = 1

GROUP BY \`organisations\`.\`organisation_name\`

ORDER BY \`organisations\`.\`organisation_name\` DESC

LIMIT 0, 10

### <font face="Arial, sans-serif">**Создание таблиц:**

Способ №1:

PreparedStatement st = **new** IQL(con).createTable(**"mytable"**, **"name %s"**, **"date %d"**, **"desc %t"**, **"price %i"**).getStatement();

Способ №2:

IQL iql = **new** IQL(con);  
iql.createTable(**"mytable"**);  
iql.addRow(**"name %s"**, **"date %d"**, **"desc %t"**, **"price %i"**);  
PreparedStatement st = iql.getStatement();

Способ №3:

IQL iql = **new** IQL(con);  
iql.createTable(**"mytable"**);  
iql.addRow(**"name %s"**);  
iql.addRow(**"date %d"**);  
iql.addRow(**"desc %t"**);  
iql.addRow(**"price %i"**);  
PreparedStatement st = iql.getStatement();

Приведет к генерации следующего SQL-кода:

CREATE TABLE \`mytable\`(\`id\` INTEGER PRIMARY KEY AUTO_INCREMENT, \`name\` VARCHAR(<font color="#0000ff">255), \`date\` INTEGER, \`desc\` TEXT, \`price\` INTEGER)

### <font face="Arial, sans-serif">**Вставка данных:**

IQL iql = **new** IQL(con);  
iql.addTable(**"mytable"**);  
iql.setInsertRows(**"name %s"**, **"register_date %d"**, **"level %i"**);  
iql.insert(**"User1"**, **"17.05.2017"**, <font color="#0000ff">4);  
iql.insert(**"User2"**, **"12.03.2016"**, <font color="#0000ff">5);  
Statement st = iql.getStatement();

Сгенерирует следующий код:

INSERT INTO \`mytable\`(\`name\`, \`register_date\`, \`level\`) VALUES ('User1', 1494968400, 4), ('User2', 1457730000, 5)

Следует отметить, что формат даты для %d, в случае получения объекта String для такого поля, по умолчанию установлен в dd.MM.yyyy

### <font face="Arial, sans-serif">**Обновление данных:**

IQL iql = **new** IQL(con);  
iql.addTable(**"organisations"**);  
iql.setUpdateRows(**"name %s"**, **"address %s"**);  
iql.update(**"New orgname"**, **"New address"**);  
iql.whereId(<font color="#0000ff">112);  
PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

UPDATE \`organisations\` SET \`name\` = 'New orgname', \`address\` = 'New address' WHERE \`organisations\`.\`id\` = 112

Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()

### <font face="Arial, sans-serif">**Операция UPSERT**

Эта операция не является прямой SQL-операцией, а является всего лишь оберткой над UPDATE и INSERT

Например, переделанный вариант предыдущего примера:

IQL iql = **new** IQL(con);  
iql.addTable(**"organisations"**);  
iql.setUpsertRows(**"name %s"**, **"address %s"**);  
iql.upsert(**"New orgname"**, **"New address"**);  
iql.whereId(<font color="#0000ff">112);  
PreparedStatement ps = iql.getStatement();

сгенерирует тот же код:

UPDATE \`organisations\` SET \`name\` = 'New orgname', \`address\` = 'New address' WHERE \`organisations\`.\`id\` = 112

Однако, если не произведено вызова метода where(), либо whereId(), например:

IQL iql = **new** IQL(con);  
iql.addTable(**"organisations"**);  
iql.setUpsertRows(**"name %s"**, **"address %s"**);  
iql.upsert(**"New orgname"**, **"New address"**);  
PreparedStatement ps = iql.getStatement();

То будет сгенерирован SQL код для вставки данных:

INSERT INTO \`organisations\`(\`name\`, \`address\`) VALUES ('New orgname', 'New address')

### <font face="Arial, sans-serif">**Удаление данных**

Удаление по id:

IQL iql = **new** IQL(con);  
iql.addTable(**"users"**);  
iql.delete(<font color="#0000ff">12);  
PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

DELETE FROM \`users\` WHERE \`users\`.\`id\` = 12

Удаление по произвольному полю:

IQL iql = **new** IQL(con);  
iql.addTable(**"users"**);  
iql.delete();  
iql.where(**"login_date %d"**, IQL.<font color="#660e7a">_**LESS**_, **"18.05.2015"**);  
PreparedStatement ps = iql.getStatement();

Сгенерирует следующий код:

DELETE FROM \`users\` WHERE \`users\`.\`login_date\` < 1431896400

Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()