## UDL_GetAddWhereForFilterByEmployee
Функция предназначена для получения фильтра справочника по работникам пользователя с учетом замещения
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByEmployee(
  Reference: Вариантный;
  UserID: Целое число;
  EmployeeReqNames: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _EmployeeReqNames_ - Массив имен реквизитов типа справочник Работники 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по работникам пользователя с учетом замещения
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByEmployee(Object; User.ID; ArrayOf("Работник"))
ChangeReferenceDataset(""; ""; AddWhere)`