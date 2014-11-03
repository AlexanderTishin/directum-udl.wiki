## UDL_WFBlockApplySpecialRights
Функция предназначена для выдачи специальных прав доступа на вложения исполнителям задания.
### Группа: 
UDL. Работа с типовыми маршрутами и ролями 
### Синтаксис: 
`UDL_WFBlockApplySpecialRights(
  WorkFlowBlock: Вариантный;
  ApplySpecialRightsProperty: Строка;
  SpecialRightsTypeProperty: Строка;
  AttachmentsProperty: Строка;
  UsersWithSpecialRightsProperty: Строка)`
### Параметры: 
* _WorkFlowBlock_ - Блок типового маршрута, значение предопределенной переменной Sender 
* _ApplySpecialRightsProperty_ - Имя параметра "Выдать особые права исполнителю" тип логическое значение 
* _SpecialRightsTypeProperty_ - Имя параметра "Тип прав" тип признак: Просмотр, Изменение, Полный 
* _AttachmentsProperty_ - Имя параметра "Вложение" тип электронный документ или коллекция электронных документов 
* _UsersWithSpecialRightsProperty_ - Имя параметра "Пользователи с особыми правами" типа список пользователей 

### Возвращаемое значение: 
В случае успеха возвращается пустая строка, в случае не удачи возвращается текст ошибки
### Описание: 
Функция выдает специальные права доступа с заменой текущих прав на вложения исполнителям задания. Функцию необходимо вызывать в событии "Старт" блока задание
### Пример: 
`UDL_WFBlockApplySpecialRights(Sender; "ApplySpecialRights"; "SpecialRightsType"; "AttachmentsForApplySpecialRights"; "UsersWithSpecialRights")`