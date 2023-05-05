# Работа с SAP SLD
## Вводные
Документация описана в DMTF CIM стандартах: на XML и на CIM over HTTP representation, также оно иногда называется WBEM.

Пейлоады запросов и ответов см в `src/test/resources/pi_SLD`, для воспроизведения достаточно постмана, в запросах надо обязательно указывать заголовки:
* CIMProtocolVersion = 1.0
* CIMOperation = MethodCall  (несмотря на то что в содержимом IMethodCall)
* CIMMethod = конкретный метод, например CreateInstance
* CIMObject = sld/active
* Content-Type = application/xml; charset=utf-8
Находить примеры пейлоадов помогает абап-система, в которой сделать тестового клиента для операций нетрудно.

## Общая последовательность работы
* Создаём Cim.LOCALNAMESPACEPATH("sld", "active") (или иной неймспейс для опытов)
* Методом SAPExt_GetObjectServer получаем краткое имя хоста SLD, оно обязательно в некоторых запросах далее
* Делаем вызовы на чтение, создание, изменение и тд
См. `src/test/kotlin/KSLDTests.kt`

## Ограничения и особенности реализации
Созданы прокси для всех базовых объектов. Не сделано: MULTIREQ, METHODCALL, PARAMVALUE, MULTIRSP, METHODRESPONSE, MULTIEXPREQ, SIMPLEEXPREQ, EXPMETHODCALL, MULTIEXPRSP, SIMPLEEXPRSP, EXPMETHODRESPONSE, EXPPARAMVALUE, CORRELATOR.

Мультизапрос и ответ сделать нетрудно, для остального надо сперва искать примеры их использования в SAP SLD.

## Файловый разбор
Изначально идеи работать с SLD по протоколу не было, а было намерение ограничиться разбором XML-файлов из контента для его поиска, но для регистрации AAE  потребовался онлайн. Тем не менее все структуры данных внутри CIM одинаковы что для онлайн (MESSAGE), что для файлов. Можно пользоваться.
