## UDL_WFBlockRevokeSpecialRights
Функция предназначена для изъятия специальных прав доступа на вложения исполнителям задания.
### Группа: 
UDL. Работа с типовыми маршрутами и ролями 
### Синтаксис: 
`UDL_WFBlockRevokeSpecialRights(
  WorkFlowBlock: Вариантный;
  ApplySpecialRightsProperty: Строка;
  SpecialRightsTypeProperty: Строка;
  AttachmentsProperty: Строка;
  UsersWithSpecialRightsProperty: Строка;
  RevokeSpecialRightsProperty: Строка)`
### Параметры: 
* _WorkFlowBlock_ - Блок типового маршрута, значение предопределенной переменной Sender 
* _ApplySpecialRightsProperty_ - Имя параметра "Выдать особые права исполнителю" тип логическое значение 
* _SpecialRightsTypeProperty_ - Имя параметра "Тип прав" тип признак: Просмотр, Изменение, Полный 
* _AttachmentsProperty_ - Имя параметра "Вложение" тип электронный документ или коллекция электронных документов 
* _UsersWithSpecialRightsProperty_ - Имя параметра "Пользователи с особыми правами" типа список пользователей 
* _RevokeSpecialRightsProperty_ - Имя параметра "Изъять права после завершения" тип логическое значение 

### Возвращаемое значение: 
В случае успеха возвращается пустая строка, в случае не удачи возвращается текст ошибки
### Описание: 
Функция изымает специальные права доступа, заменяя права на просмотр вложений исполнителям задания. Функцию необходимо вызывать в событии "Завершение" блока задание
### Пример: 
`UDL_WFBlockRevokeSpecialRights(Sender; "ApplySpecialRights"; "SpecialRightsType"; "AttachmentsForApplySpecialRights"; "UsersWithSpecialRights"; "RevokeSpecialRights")`