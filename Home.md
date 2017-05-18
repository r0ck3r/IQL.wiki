## <font face="Arial, sans-serif">_**Преимущества**_</font>

1.  <font face="Calibri, sans-serif">Исключение синтаксических ошибок при составлении запроса</font>

2.  <font face="Calibri, sans-serif">Запросы INSERT и UPDATE в SQL, несмотря на схожесть операций, имеют абсолютно разный вид</font>

3.  <font face="Calibri, sans-serif">Упрощение работы с входными данными - не нужно использовать методы setString(), setInt() и другие методы ввода данных из PreparedStatment, достаточно просто ввести соотвествующие переменные</font>

4.  <font face="Calibri, sans-serif">Операция UPSERT, которая вставит, либо обновит запись если указан WHERE</font>

5.  <font face="Calibri, sans-serif">Генерация исключения, если DELETE или UPDATE выполняются без WHERE</font>

6.  <font face="Calibri, sans-serif">Возможность дополнительной обработки строк перед вставкой (при помощи специального функционального интерфейса)</font>

7.  <font face="Calibri, sans-serif">Подстветка синтаксиса при использовании IDE (чего, обычно, лишена прямая запись SQL-запросов)</font>

8.  <font face="Calibri, sans-serif">Автоматический парсинг даты из числа int, из строки String, либо из объекта Date</font>

9.  <font face="Calibri, sans-serif">Порядок команд не имеет значения, например GROUP BY можно указать после LIMIT, WHERE после ORDER BY, а JOIN перед SELECT</font>

10.  <font face="Calibri, sans-serif">Каждый запрос начинается с ввода таблиц, например для запроса SELECT сначала добавляются необходимые таблицы методом addTable(), тоже самое нужно сделать и для запросов UPDATE, INSERT, DELETE</font>

11.  <font face="Calibri, sans-serif">Может вернуть сгенерированный SQL-код, в отличие от PreparedStatement</font>

12.  <font face="Calibri, sans-serif">Упрощение многострочной вставки данных - не нужно конкатенировать запросы - достаточно просто вызывать метод insert() для каждой новой строки</font>

## <font face="Arial, sans-serif">_**Встроенные константы**_</font>

### <font face="Arial, sans-serif">**Операции сравнения WHERE:**</font>

<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**EQUAL** _</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"="**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**NOT**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">_</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**EQUAL**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"!="**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**MORE**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**">"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**MORENEQUAL**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**">="**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LESSNEQUAL**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"<="**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LESS**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"<"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**ISNULL**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"isnull"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**ISNTNULL**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"isntnull"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LIKE**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"like"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  

<font face="Arial, sans-serif">**Направления для JOIN:**</font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN**_</font></font><font face="Arial, sans-serif">**_**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**FULL**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"full"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">_</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LEFT**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"left"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">_</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**RIGHT**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"right"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  

<font face="Arial, sans-serif">**Типы JOIN:**</font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN**_</font></font><font face="Arial, sans-serif">**_**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**OUTER**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"outer"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">_</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**INNER**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"inner"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  

<font face="Arial, sans-serif">**Направления сортировки:**</font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**ASC**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"asc"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>  
<font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**DESC**_</font></font><font color="#000000"> <font face="DejaVu Sans Mono, serif">=</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"desc"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">;</font></font>

## <font face="Arial, sans-serif">_**Типы данных в запросах**_</font>

<table width="1375" cellspacing="0" cellpadding="7"><colgroup><col width="69"> <col width="215"> <col width="1047"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Arial, sans-serif">**Тип IQL**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Arial, sans-serif">**Тип при создании таблицы**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Arial, sans-serif">**Тип при вставке в запрос**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%s**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">VARCHAR(255)</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">String, дополнительно обрабатываемый перед вставкой при помощи функционального интерфейса StringFilter, заданного статическим методом setStringFilte()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%v**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">VARCHAR(255)</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">String без дополнительной обработки (Только экранирование символа одинарной кавычки)</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%t**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">TEXT</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">String, с дополнительной обработкой перед вставкой при помощи функционального интерфейса StringFilter, указанного статическим методом setTextFilter()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%i**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">INTEGER</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">int, без дополнительных обработок</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%d**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">INTEGER</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">int, Date, либо String. В последнем случае String будет обработан при помощи SimpleDateFormat и форматирующей строки, заданной статическим методом</font> <font color="#000000"><font face="DejaVu Sans Mono, serif">setDateFormat()</font></font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="69">

<font face="Calibri, sans-serif">**%b**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="215">

<font face="Calibri, sans-serif">BOOL</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="1047">

<font face="Calibri, sans-serif">boolean, либо String</font>

</td>

</tr>

</tbody>

</table>

## <font face="Arial, sans-serif">_**Методы и интерфейсы**_</font>

### <font face="Arial, sans-serif">**Интерфейс StringFilter**</font>

<font face="Calibri, sans-serif">Это функциональный интерфейс, который служит для обработки строк. Его метод:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">String filter(String in);</font></font>

### <font face="Arial, sans-serif">**Методы:**</font>

<table width="1414" cellspacing="0" cellpadding="7"><colgroup><col width="745"> <col width="639"></colgroup>

<tbody>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font face="Arial, sans-serif">**Метод**</font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Arial, sans-serif">**Описание**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000080"><font face="Calibri, sans-serif">**static void** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**setStringFilter(StringFilter sf)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает дополнительную фильтрацию для строки типа %s перед вставкой в запрос</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000080"><font face="Calibri, sans-serif">**static void** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**setTextFilter(StringFilter sf)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает дополнительную фильтрацию для строки типа %t перед вставкой в запрос</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000080"><font face="Calibri, sans-serif">**static void** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**setDateFormat(String format)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Формат парсинга даты, указываемый для SimpleDateFormat, который будет использован, если вставляемые данные типа %d имеют тип String. По умолчанию dd.MM.yyyy</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000080"><font face="Calibri, sans-serif">**void** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**reset()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Сбрасывает IQL в исходное состояние (Кроме соединения)</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL setConnection(Connection con)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает соединение с БД</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL addTable(String... tables)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Добавление таблиц в запрос. Этот метод должен вызываться первым для всех запросов, кроме createTable()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL setTable(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает активную таблицу. Действует на select(), where(), whereId(), groupBy(), orderBy()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL setInsertRows(String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает столбцы для вставки данных.</font> <font face="Calibri, sans-serif">**Имена столбцов должны указываться с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL insert(Object... data)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Вставляет данные в столбцы, указанные методом setInsertRows(). Может вызываться многократно для вставки двух и более строк</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL setUpdateRows(String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает столбцы для обновления данных.</font> <font face="Calibri, sans-serif">**Имена столбцов указываются с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL update(Object... data)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Вставляет данные в столбцы, указанные методом setUpdateRows();</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL setUpsertRows(String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Устанавливает столбцы для вставки, либо обновления данных.</font> <font face="Calibri, sans-serif">**Имена столбцов указываются с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL upsert(Object... data)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Вставляет, либо обновляет данные в столбцах, указанных методом setUpsertRows()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL delete(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**id)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Удаляет запись с указанным id из таблицы</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL delete()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Удаляет запись из таблицы</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL createTable(String tableName, String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Создает таблицу</font> <font face="Calibri, sans-serif">**tableName**</font> <font face="Calibri, sans-serif">со столбцами</font> <font face="Calibri, sans-serif">**rows**</font><font face="Calibri, sans-serif">.</font> <font face="Calibri, sans-serif">**Имена столбцов указываются с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL createTable(String tableName)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Создает таблицу</font> <font face="Calibri, sans-serif">**tableName**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL addRow(String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Добавляет столбцы в создаваемую таблицу.</font> <font face="Calibri, sans-serif">**Имена столбцов указываются с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL addRow(String row)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Добавляет столбец в создаваемую таблицу.</font> <font face="Calibri, sans-serif">**Имя столбца указывается с типом данных**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL select(String... rows)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Производит выборку всех полей, если параметры не указаны, либо указанных полей из активной таблицы. Вместе с именем таблицы можно указать псевдоним через пробел, иначе псевдоним будет указан в виде</font> <font face="Calibri, sans-serif">**таблица_поле**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL selectRaw(String select)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Произвольный параметр для SELECT, например COUNT(*). Этот метод нельзя использовать вместе с select()</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL openBracket()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Открытие скобки для WHERE</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL closeBracket()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Закрытие скобки для WHERE</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL where(String what, String operation, Object value)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Условие для WHERE, где:</font>

<font face="Calibri, sans-serif">**what**</font> <font face="Calibri, sans-serif">- столбец активной таблицы для которого указывается сравнение.</font> <font face="Calibri, sans-serif">**Имя столбца указывается с типом данных**</font>

<font face="Calibri, sans-serif">**operation**</font> <font face="Calibri, sans-serif">- операция сравнения (константа, либо ее литеральное значение</font>

<font face="Calibri, sans-serif">**value**</font> <font face="Calibri, sans-serif">- значение, с которым сравнивается столблец</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL where(String what, String operation)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Условие для WHERE, не требующее значение (для операций IQL.ISNULL и IQL.ISNTNULL)</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL whereId(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**value)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Условие сравнения id для активной таблицы</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL or()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Логическая операция OR, соединяющая условия. После использования сбрасывается в AND</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL and()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Логическая операция AND, соединяющая условия. Используется по-умолчанию</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL groupBy(String row,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**tableIndex)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Группировка полученных данных по столбцу</font> <font face="Calibri, sans-serif">**row**</font> <font face="Calibri, sans-serif">таблицы под номером</font> <font face="Calibri, sans-serif">**tableIndex**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL groupBy(String row)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Группировка полученных данных по столбцу</font> <font face="Calibri, sans-serif">**row**</font> <font face="Calibri, sans-serif">активной таблицы</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL orderBy(String row, String type,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**tableIndex)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Сортировка, где</font>

<font face="Calibri, sans-serif">**row**</font> <font face="Calibri, sans-serif">- имя столбца, по которому осуществляется сортировка</font>

<font face="Calibri, sans-serif">**type**</font> <font face="Calibri, sans-serif">- направление сортировки (константа, либо ее литеральное значение)</font>

<font face="Calibri, sans-serif">**tableIndex**</font> <font face="Calibri, sans-serif">- номер таблицы</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL orderBy(String row,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**tableIndex)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Сортировка по полю</font> <font face="Calibri, sans-serif">**row** </font><font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**tableIndex**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL orderBy(String row, String type)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Сортировка по полю</font> <font face="Calibri, sans-serif">**row**</font> <font face="Calibri, sans-serif">из активной таблицы в направлении</font> <font face="Calibri, sans-serif">**type**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL limit(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**from,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**to)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">LIMIT с</font> <font face="Calibri, sans-serif">**from**</font> <font face="Calibri, sans-serif">по</font> <font face="Calibri, sans-serif">**to**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL limit(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**limit)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">LIMIT с</font> <font face="Calibri, sans-serif">**0**</font> <font face="Calibri, sans-serif">по</font> <font face="Calibri, sans-serif">**limit**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL join(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index1, String row1,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index2, String row2, String side, String type)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Объединение таблиц по полю</font> <font face="Calibri, sans-serif">**row1**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index1**</font> <font face="Calibri, sans-serif">с полем</font> <font face="Calibri, sans-serif">**row2**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index2**</font> <font face="Calibri, sans-serif">с направлением</font> <font face="Calibri, sans-serif">**side**</font> <font face="Calibri, sans-serif">и типом</font> <font face="Calibri, sans-serif">**type**</font><font face="Calibri, sans-serif">, где</font> <font face="Calibri, sans-serif">**side**</font> <font face="Calibri, sans-serif">принимает значение одной из констант</font> <font face="Calibri, sans-serif">**IQL.**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN_LEFT**_</font></font><font face="Calibri, sans-serif">,</font> <font face="Calibri, sans-serif">**IQL.**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**JOIN_RIGHT**_</font></font><font face="Calibri, sans-serif">,</font> <font face="Calibri, sans-serif">**IQL**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**.JOIN_FULL**_</font></font><font face="Calibri, sans-serif">, а</font> <font face="Calibri, sans-serif">**type**</font> <font face="Calibri, sans-serif">- значения констант</font> <font face="Calibri, sans-serif">**IQL.**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**INNER**_</font></font><font face="Calibri, sans-serif">, либо</font> <font face="Calibri, sans-serif">**IQL.**</font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**OUTER**_</font></font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL join(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index1, String row1,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index2, String row2, String typeOrSide)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Объединение таблиц по полю</font> <font face="Calibri, sans-serif">**row1**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index1**</font> <font face="Calibri, sans-serif">с полем</font> <font face="Calibri, sans-serif">**row2**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index2**</font><font face="Calibri, sans-serif">, где</font> <font face="Calibri, sans-serif">**typeOrSide**</font> <font face="Calibri, sans-serif">принимает направление, либо тип объединения</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**IQL join(**</font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index1, String row1,** </font></font><font color="#000080"><font face="DejaVu Sans Mono, serif">**int** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">**index2, String row2)**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Объединение таблиц по полю</font> <font face="Calibri, sans-serif">**row1**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index1**</font> <font face="Calibri, sans-serif">с полем</font> <font face="Calibri, sans-serif">**row2**</font> <font face="Calibri, sans-serif">из таблицы под номером</font> <font face="Calibri, sans-serif">**index2**</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**PreparedStatement getStatement()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Получает объект типа PreparedStatement, содержащий сформированный запрос.</font>

</td>

</tr>

<tr valign="top">

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="745">

<font color="#000000"><font face="Calibri, sans-serif">**String getSQL()**</font></font>

</td>

<td style="border: 1px solid #bdd6ee; padding: 0cm 0.19cm" width="639">

<font face="Calibri, sans-serif">Получает сформированный запрос в виде текстовой строки. (Экранируется при помощи внутреннего фильтра -</font> <font face="Calibri, sans-serif">**может быть небезопасно**</font><font face="Calibri, sans-serif">, поэтому лучше использовать только для отладки)</font>

</td>

</tr>

</tbody>

</table>

## <font face="Arial, sans-serif">_**Примеры использования**_</font>

### <font face="Arial, sans-serif">**Простая выборка:**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Connection con = DriverManager.</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">_getConnection_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"url"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"login"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"password"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select();</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Этот же код можно записать следующим образом:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con).addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).select().getStatement();</font></font>

<font face="Calibri, sans-serif">Этот код создаст объекст типа PreparedStatement с SQL кодом:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">SELECT * FROM \`table1\`</font></font>

### <font face="Arial, sans-serif">**Условия:**</font>

<font face="Calibri, sans-serif">Простое условие:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select();</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**EQUAL**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">11</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Сгенерированный код:</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">SELECT * FROM \`table1\` WHERE \`table1\`.\`id\` =</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">11</font></font>

<font face="Calibri, sans-serif">Сложное условие:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select();</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**EQUAL**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">11</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">openBracket().</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LIKE**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"John%"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).or().where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LIKE**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"Michael%"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">closeBracket();</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">SQL:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">SELECT * FROM \`table1\` WHERE \`table1\`.\`id\` =</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">11</font> </font><font color="#000000"><font face="DejaVu Sans Mono, serif">AND (\`table1\`.\`name\` LIKE</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**'John%'** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">OR \`table1\`.\`name\` LIKE</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**'Michael%'**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">)</font></font>

### <font face="Arial, sans-serif">**Выборка определенных полей:**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>  

<font color="#000000"><font face="DejaVu Sans Mono, serif">Сгенерирует следующий SQL-код:</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">SELECT \`table1\`.\`id\` AS \`table1_id\`, \`table1\`.\`name\` AS \`table1_name\` FROM \`table1\`</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Как видно из примера - указание полей для метода select() приводит к указанию в запросе псевдонимов полей при помощи AS в виде</font> </font><font color="#000000"><font face="DejaVu Sans Mono, serif">_**имятаблицы_имяполя**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">. Это сделано для того, чтобы имена столбцов не накладывались друг на друга при объединении таблиц. Для указания собственного псевдонима для поля его нужно ввести через пробел после самого имени поля:</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name name"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>

<font face="Calibri, sans-serif">Например:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"table1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name username"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Приведет к созданию следующего кода:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">SELECT \`table1\`.\`id\` AS \`id\`, \`table1\`.\`name\` AS \`username\` FROM \`table1\`</font></font>

### <font face="Arial, sans-serif">**Объединение таблиц:**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"users"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"messages"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.join(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">1</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">2</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"user_id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setTable(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">1</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id user_id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"login login"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setTable(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">2</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id message_id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"date"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"text text"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Сгенерирует следующий код:</font>

<font face="Calibri, sans-serif">SELECT</font>

<font face="Calibri, sans-serif">\`users\`.\`id\` AS \`user_id\`,</font>

<font face="Calibri, sans-serif">\`users\`.\`login\` AS \`login\`,</font>

<font face="Calibri, sans-serif">\`messages\`.\`id\` AS \`message_id\`,</font>

<font face="Calibri, sans-serif">\`messages\`.\`date\` AS \`messages_date\`,</font>

<font face="Calibri, sans-serif">\`messages\`.\`text\` AS \`text\`</font>

<font face="Calibri, sans-serif">FROM \`users\`</font>

<font face="Calibri, sans-serif">JOIN \`messages\` ON \`users\`.\`id\` = \`messages\`.\`user_id\`</font>

### <font face="Arial, sans-serif">**Выборка из нескольких таблиц с LIMIT, GROUP BY и ORDER BY**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"users"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisation_user"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisations"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">//Номера таблиц 1 2 3</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.join(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">1</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">2</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"user_id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.join(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">2</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisation_id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">3</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"id"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setTable(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">1</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"login login"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"login %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LIKE**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"d0%"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setTable(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">3</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).select(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisation_name orgname"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"type %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"="**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">1</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.groupBy(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisation_name"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">3</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.orderBy(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisation_name"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**DESC**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">3</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.limit(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">10</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Сгенерирует следующий код:</font>

<font face="Calibri, sans-serif">SELECT</font>

<font face="Calibri, sans-serif">\`users\`.\`login\` AS \`login\`,</font>

<font face="Calibri, sans-serif">\`organisations\`.\`organisation_name\` AS \`orgname\`</font>

<font face="Calibri, sans-serif">FROM \`users\`</font>

<font face="Calibri, sans-serif">JOIN \`organisation_user\` ON \`users\`.\`id\` = \`organisation_user\`.\`user_id\`</font>

<font face="Calibri, sans-serif">JOIN \`organisations\` ON \`organisation_user\`.\`organisation_id\` = \`organisations\`.\`id\`</font>

<font face="Calibri, sans-serif">WHERE</font>

<font face="Calibri, sans-serif">\`users\`.\`login\` LIKE 'd0%' AND</font>

<font face="Calibri, sans-serif">\`organisations\`.\`type\` = 1</font>

<font face="Calibri, sans-serif">GROUP BY \`organisations\`.\`organisation_name\`</font>

<font face="Calibri, sans-serif">ORDER BY \`organisations\`.\`organisation_name\` DESC</font>

<font face="Calibri, sans-serif">LIMIT 0, 10</font>

### <font face="Arial, sans-serif">**Создание таблиц:**</font>

<font face="Calibri, sans-serif">Способ №1:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con).createTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"mytable"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"date %d"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"desc %t"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"price %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">).getStatement();</font></font>

<font face="Calibri, sans-serif">Способ №2:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.createTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"mytable"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addRow(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"date %d"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"desc %t"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"price %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Способ №3:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.createTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"mytable"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addRow(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addRow(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"date %d"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addRow(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"desc %t"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addRow(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"price %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Приведет к генерации следующего SQL-кода:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">CREATE TABLE \`mytable\`(\`id\` INTEGER PRIMARY KEY AUTO_INCREMENT, \`name\` VARCHAR(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">255</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">), \`date\` INTEGER, \`desc\` TEXT, \`price\` INTEGER)</font></font>

### <font face="Arial, sans-serif">**Вставка данных:**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"mytable"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setInsertRows(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"register_date %d"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"level %i"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.insert(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"User1"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"17.05.2017"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">4</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.insert(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"User2"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"12.03.2016"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">5</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">Statement st = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Сгенерирует следующий код:</font>

<font face="Calibri, sans-serif">INSERT INTO \`mytable\`(\`name\`, \`register_date\`, \`level\`) VALUES ('User1', 1494968400, 4), ('User2', 1457730000, 5)</font>

<font face="Calibri, sans-serif">Следует отметить, что формат даты для %d, в случае получения объекта String для такого поля, по умолчанию установлен в dd.MM.yyyy</font>

### <font face="Arial, sans-serif">**Обновление данных:**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisations"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setUpdateRows(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"address %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.update(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New orgname"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New address"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.whereId(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">112</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Сгенерирует следующий код:</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">UPDATE \`organisations\` SET \`name\` = 'New orgname', \`address\` = 'New address' WHERE \`organisations\`.\`id\` = 112</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()</font></font>

### <font face="Arial, sans-serif">**Операция UPSERT**</font>

<font face="Calibri, sans-serif">Эта операция не является прямой SQL-операцией, а является всего лишь оберткой над UPDATE и INSERT</font>

<font face="Calibri, sans-serif">Например, переделанный вариант предыдущего примера:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisations"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setUpsertRows(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"address %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.upsert(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New orgname"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New address"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.whereId(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">112</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">сгенерирует тот же код:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">UPDATE \`organisations\` SET \`name\` = 'New orgname', \`address\` = 'New address' WHERE \`organisations\`.\`id\` = 112</font></font>

<font face="Calibri, sans-serif">Однако, если не произведено вызова метода where(), либо whereId(), например:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"organisations"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.setUpsertRows(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"name %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"address %s"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.upsert(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New orgname"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"New address"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">То будет сгенерирован SQL код для вставки данных:</font>

<font face="Calibri, sans-serif">INSERT INTO \`organisations\`(\`name\`, \`address\`) VALUES ('New orgname', 'New address')</font>

### <font face="Arial, sans-serif">**Удаление данных**</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Удаление по id:</font></font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"users"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.delete(</font></font><font color="#0000ff"><font face="DejaVu Sans Mono, serif">12</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Сгенерирует следующий код:</font>

<font face="Calibri, sans-serif">DELETE FROM \`users\` WHERE \`users\`.\`id\` = 12</font>

<font face="Calibri, sans-serif">Удаление по произвольному полю:</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">IQL iql =</font> </font><font color="#000080"><font face="DejaVu Sans Mono, serif">**new** </font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">IQL(con);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.addTable(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"users"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.delete();</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">iql.where(</font></font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"login_date %d"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">, IQL.</font></font><font color="#660e7a"><font face="DejaVu Sans Mono, serif">_**LESS**_</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">,</font> </font><font color="#008000"><font face="DejaVu Sans Mono, serif">**"18.05.2015"**</font></font><font color="#000000"><font face="DejaVu Sans Mono, serif">);</font></font>  
<font color="#000000"><font face="DejaVu Sans Mono, serif">PreparedStatement ps = iql.getStatement();</font></font>

<font face="Calibri, sans-serif">Сгенерирует следующий код:</font>

<font face="Calibri, sans-serif">DELETE FROM \`users\` WHERE \`users\`.\`login_date\` < 1431896400</font>

<font color="#000000"><font face="DejaVu Sans Mono, serif">Стоит отметить, что методы getStatement() и getSQL() для этого запроса могут выбросить исключение InsecureOperationException (RuntimeException), если не вызван ни один из методов where() или whereId()</font></font>