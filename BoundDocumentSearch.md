## UDL_BoundDocumentSearch
Функция предназначена для поиска связанных с объектом документов
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_BoundDocumentSearch(
  ObjectInfo: Вариантный;
  [Mode: Строка = 'Show'];
  DepartmentContext: Строка)`
### Параметры: 
* _ObjectInfo_ - Инфо справочника IReferenceInfo или документа IEDocumentInfo 
* _Mode_ - Show - отображает результат поиска на экране, Execute - функция возвращает результат поиска IContents 
* _DepartmentContext_ - Значение для Application.DepartmentContext 

### Возвращаемое значение: 
Если Mode == Execute, то возвращается список связанных документов IContents
### Описание: 
Функция осуществляет поиск связанных с объектом документов.
Если задан DepartmentContext, то в Application.DepartmentContext указывается это значение.
### Пример:
`ContractCode = Object.Requisites(SYSREQ_CODE).AsString
UDL_BoundDocumentSearch(Object.Info; "Show"; ContractCode)`