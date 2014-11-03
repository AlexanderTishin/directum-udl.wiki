## UDL_GiveAccessToSQLTable
Функция предназначена для предоставления доступа select, update, insert, delete на SQL-таблицу или select на представление (View) для [IS-Builder Users], [ISBuilderSystem] 
### Группа: 
UDL. Прочие функции 
### Синтаксис: 
`UDL_GiveAccessToSQLTable(
  TableName: Строка;
  [Type: Строка = 'Table'])`
### Параметры: 
* _TableName_ - Имя SQL таблицы 
* _Type_ - Тип объекта SQL:
 * Table - SQL таблица
 * View - Имя представления (View) 
 
### Возвращаемое значение: 
В случае возникновения ошибки, возвращается текст ошибки, иначе пустая строка
### Описание: 
Функция предоставляет доступ select, update, insert, delete на SQL-таблицу или select на представление (View) для [IS-Builder Users], [ISBuilderSystem]
### Пример: 
`UDL_GiveAccessToSQLTable("dbo.TableName"; "Table")`