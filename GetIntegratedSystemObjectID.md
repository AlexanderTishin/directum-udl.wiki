## UDL_GetIntegratedSystemObjectID
Функция предназначена для получения значения идентификатора записи справочника интегрированной системы по значению идентификатора записи справочника DIRECTUM
### Группа: 
UDL. Интеграция систем 
### Синтаксис: 
`UDL_GetIntegratedSystemObjectID(
  DirectumID: Целое число;
  DIRECTUMReferenceName: Строка;
  ISCode: Строка;
  ISReferenceName: Строка;
  KeyFields: Строка)`
### Параметры: 
* _DirectumID_ - Идентификатор записи справочника в DIRECTUM 
* _DIRECTUMReferenceName_ - Имя справочника в DIRECTUM 
* _ISCode_ - Код интегрированной системы 
* _ISReferenceName_ - Имя справочника интегрированной системы 
* _KeyFields_ - Имена полей в таблице MBAnalit, которые содержат идентификатор записи справочника интегрированной системы 

### Возвращаемое значение: 
Идентификатор интегрированной системы
### Описание: 
Функция определяет значение идентификатора записи справочника интегрированной системы по значению идентификатора записи справочника DIRECTUM
### Пример: 
`SystemObjectID = UDL_GetIntegratedSystemObjectID(DirectumID; "Contracts"; "1С"; "КСД"; "Kod")`