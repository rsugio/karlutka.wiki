# Работа с SAP SLD

## Вводные
Документация описана в DMTF CIM стандартах: на XML и на CIM over HTTP representation, также оно иногда называется WBEM.

Пейлоады запросов и ответов см в `/test/resources/pi_SLD`, для воспроизведения достаточно постмана, в запросах надо обязательно указывать заголовки:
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

