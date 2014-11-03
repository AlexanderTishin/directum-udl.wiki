## UDL_UserIsGroupMember
Функция предназначена для проверки входит ли пользователь в группу пользователей
### Группа: 
UDL. Работа с пользователями и работниками 
### Синтаксис: 
`UDL_UserIsGroupMember(
  User: Вариантный;
  GroupName: Строка;
  GroupCode: Строка;
  [WithSubstitution: Логический = False])`
### Параметры: 
* _User_ - Пользователь, IUser 
* _GroupName_ - Имя группы пользователей 
* _GroupCode_ - Код группы пользователей 
* _WithSubstitution_ - True - с учетом замещения пользователей, False - без учета замещения пользователей 

### Возвращаемое значение: 
True - пользователь входит в группу, False - пользователь не входит в группу
### Описание: 
Функция проверяет входит ли пользователь в группу пользователей
### Пример: 
`CurrentUser = UDL_GetCurrentUser()
if UDL_UserIsGroupMember(CurrentUser; "BOSS"; ""; False)
  // ...
endif`