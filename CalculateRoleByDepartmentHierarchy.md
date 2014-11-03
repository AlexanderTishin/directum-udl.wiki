## UDL_CalculateRoleByDepartmentHierarchy
Функция предназначена для вычисления исполнителей роли по иерархии руководителей подразделений
### Группа: 
UDL. Работа с типовыми маршрутами и ролями 
### Синтаксис: 
`UDL_CalculateRoleByDepartmentHierarchy(
  Task: Вариантный;
  DepartmentCode: Строка;
  [Index: Целое число = 0];
  [ExcludeInitiator: Логический = True];
  RoleMembers: Вариантный)`
### Параметры: 
* _Task_ - ITask - объект задача 
* _DepartmentCode_ - Код подразделения 
* _Index_ - Номер в иерархии руководителей подразделений. Нумерация начинается с 0 
* _ExcludeInitiator_ - Признак необходимости исключения инициатора задачи из исполнителей роли 
* _RoleMembers_ - Предопределенная переменная Result в вычисляемой роли типа IUserList 

### Возвращаемое значение: 
Параметр RoleMembers является выходным параметром
### Описание: 
Функция вычисляет пользователей по иерархии руководителей подразделений и добавляет их в исполнителей роли. Исключаются дублирующие пользователи.
### Пример: 
`Params = Object.WorkFlowParams
PerformerInfo = Params.ValueByName('ОтветственныйИсполнитель').Value
Index = Params.ValueByName('НомерОчередногоРуководителя').Value 
if Assigned(PerformerInfo)
  DepartmentCode = GetRequisiteValueAsString('РАБ';; 'Подразделение';; True; PerformerInfo.ID)
  UDL_CalculateRoleByDepartmentHierarchy(Object; DepartmentCode; Index; True; Result)
endif`