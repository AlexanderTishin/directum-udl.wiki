## UDL_GetAddWhereForFilterByDepartmentEmployeeDetail
Функция предназначена для получения фильтра справочника по подразделению работников (из табличного раздела) пользователя с учетом замещения
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByDepartmentEmployeeDetail(
  Reference: Вариантный;
  UserID: Целое число;
  EmployeeReqNames: Вариантный;
  DetailDataSet: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _EmployeeReqNames_ - Массив имен реквизитов типа справочник Работники 
* _DetailDataSet_ - Детальный раздел справочника IDataSet 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по подразделению работников (из табличного раздела) пользователя с учетом замещения
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByDepartmentEmployeeDetail(Object; User.ID; ArrayOf("РаботникТ"); Object.DetailDataSet(1))
ChangeReferenceDataset(""; ""; AddWhere)`