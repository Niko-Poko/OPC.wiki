# OPC
## 1.Описание
OPC (аббр. от англ. Open Platform Communications, ранее англ. OLE for Process Control) – это набор программных технологий, которые предоставляют единый интерфейс для управления различными устройствами и обмена данными. Спецификации OPC были разработаны международной некоммерческой организацией OPC Foundation, которую создали в 1994 году ведущие производители средств промышленной автоматизации. Целью создания OPC было предоставить инженерам универсальный интерфейс для управления различными устройствами.
Подстандарты:
1. OPC DA (Data Access) — наиболее распространённый стандарт. Описывает набор функций обмена данными в реальном времени с ПЛК, РСУ, ЧМИ, ЧПУ и другими устройствами.
2. OPC HDA (Historical Data Access)предоставляет доступ к уже сохраненным данным и истории.
3. OPC AE (Alarms & Events — предоставляет функции уведомления по требованию о различных событиях: аварийные ситуации, действия оператора, информационные сообщения и другие.
4. OPC Batch— предоставляет функции шагового и рецептурного управления технологическим процессом.
5. OPC DX (Data eXchange) — предоставляет функции организации обмена данными между OPC-серверами через сеть Ethernet. Основное назначение — создание шлюзов для обмена данными между устройствами и программами разных производителей.
6. OPC Security — определяет функции организации прав доступа клиентов к данным OPC-сервера.
7. OPC XML-DA (XML-Data Access) — предоставляет гибкий, управляемый правилами формат обмена данными через XML, SOAP и HTTP.
8. OPC Complex Data — дополнительные спецификации к OPC DA и XML-DA, которые позволяют серверам работать со сложными типами данных, такими как бинарные структуры и XML-документы.
9. OPC Commands — набор программных интерфейсов, который позволяет ОРС клиентам и серверам идентифицировать, посылать и контролировать команды, исполняемые в контроллере или модуле ввода-вывода.
10. OPC UA (Unified Architecture)— последняя по времени выпуска спецификация, которая основана не на технологии Microsoft COM, что предоставляет кроссплатформенную совместимость.
С учетом наибольшего распространения, наибольшей интерес предоставляют OPC DA и OPC UA. Важные особенности которых:
OPC DA - Привязан к технологиям OLE, ActiveX и COM/DCOM (Семейство Windows-системам), что указывает на необходимость учета преимуществ легкости интеграции и недостатовков наследованных потенциальных уязвимостей. 

![Структурная схема](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#RjZNdT4MwFIZ%2FDZcaPsYyLwdueqHGZIlG7zpaSmPLaUrZwF9vC%2B2ALEvkhsNzPnp6zkuQ5KJ7UkhWr4AJD%2BIQd0HyGMRxlG7W5mVJP5KHdToCqhh2QRM4sF%2FiYOhoyzBpFoEagGsml7CAuiaFXjCkFJyXYSXw5akSUXIFDgXi1%2FSTYV2NdJOGE38mjFb%2B5Ch0HoF8sANNhTCcZyjZBUmuAPRoiS4n3A7Pz2XM29%2FwXhpTpNb%2FSVgVPQj4qrJOnfhHSd%2F6%2Ffedq3JCvHUXds3q3k%2FA9C2tycQwquxElGZmQC%2FoSPg7NEwzqI3%2FCFqDMAHcOjJU%2FFAFbY1z4KCGUkk5PLMaW86ozdUgDUWNHFdYso6YrrPhyK2noSfGrrS2Atja68Z7Jou4vVetMVvJAWFjCIIZ4uyokOrNJwkTGyiie1lTU8jd2%2FRBupsDjS5rMvomIIi2tUKf4KXspB17UZwnoaR%2B%2B9VMJKvIC9SJk15qT%2FuzVxhX6D8nqQy%2B2Q%2BX7P4A)






|                    |                    |                    |                    |
|--------------------|--------------------|--------------------|--------------------|
|1.   | OPC DA         || |
|2.   | OPC HDA         || |
|3.   | OPC AE           || |
|4.   | OPC Batch         || |
|5.   | OPC DX          || |
|6.   | OPC Security    || |
|7.   | OPC XML-DA      | || 
|8.   | OPC Complex Data  |— | |
|9.   | OPC Commands    |—| |
|10.  | OPC UA        | | |