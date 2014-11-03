## UDL_GetProgressText
Функция предназначена для вычисления процента выполнения и оставшегося времени для строки прогресса IProgress
### Группа: 
UDL. Прочие функции 
### Синтаксис: 
`UDL_GetProgressText(
  StartTime: Дата;
  Progress: Вариантный)`
### Параметры: 
* _StartTime_ - Дата и время начала 
* _Progress_ - Строка прогресса IProgress 

### Возвращаемое значение: 
Строка в формате:

Завершено: 10%
Прошло времени: 00:00:01 осталось: 00:00:09
 
### Описание: 
Функция вычисляет процент выполнения и оставшееся время для строки прогресса IProgress
### Пример: 
`Progress = CreateProgress(; 10; True;; 2)
Progress.Show
StartTime = ServerDateTime()
...
Progress.Next
Progress.Text = UDL_GetProgressText(StartTime; Progress)`