## UDL_GetIntegratedSystemObjectKeyFields
Функция предназначена для получения SQL-имен полей ключевых реквизитов справочника DIRECTUM
### Группа: 
UDL. Интеграция систем 
### Синтаксис: 
`UDL_GetIntegratedSystemObjectKeyFields(
  IntegratedSystemsDataExchangeSettingsID: Целое число;
  [Section: Целое число = 0])`
### Параметры: 
* _IntegratedSystemsDataExchangeSettingsID_ - ИД записи справочника Настройки обмена данными с интегрированными системами 
* _Section_ - Номер секции: 0 - Карточка, 1..12 - Номера табличных разделов 

### Возвращаемое значение: 
Строка содержащая SQL-имена полей ключевых реквизитов справочника
### Описание: 
Функция определяет SQL-имена полей ключевых реквизитов справочника DIRECTUM
### Пример: 
`KeyFields = UDL_GetIntegratedSystemObjectKeyFields(IntegratedSystemsDataExchangeSettingsID; 0)`