## UDL_AttachedToTaskSearch
Функция предназначена для поиска задач, в которые вложен объект
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_AttachedToTaskSearch(
  ObjectInfo: Вариантный;
  [Mode: Строка = 'Show'])`
### Параметры: 
* _ObjectInfo_ - Инфо справочника IReferenceInfo или документа IEDocumentInfo 
* _Mode_ - Show - отображает результат поиска на экране, Execute - функция возвращает результат поиска IContents 
 
### Возвращаемое значение: 
Если Mode == Execute, то возвращается список задач IContents
## Описание: 
Функция осуществляет поиск задач, в которые вложен объект.
### Пример: 
`UDL_AttachedToTaskSearch(Object.Info; "Show")`