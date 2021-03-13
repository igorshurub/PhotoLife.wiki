# PhotoLife


## Информация о проекте


### Режимы
Разработанная нами программа “PhotoLife” будет работать в двух режимах: “просмотр” и “редактирование”. Отличие между ними состоит в том, что пользователю в режиме “просмотр” будет разрешено просматривать фотографии и их характеристики,в свою очередь, в режиме “редактирование”  существует возможность пользоваться не только всеми функциями режима “просмотр”, но и дополнительно изменять характеристики фотографий, например, повысить контрастность, изменить экспозицию, добавить различные эффекты (фильтры) и так далее (однако для этого режима потребуется авторизация).


### Авторизация
При запуске программы “PhotoLife” пользователю будет предложен выбор режима работы: “просмотр” или “редактирование”. От выбора пользователя будет зависеть “дальнейшее развитие событий”, то есть в случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться (или зарегистрироваться). Авторизация происходит с помощью введения пользователем логина и пароля, удовлетворяющим требования к безопасности надежного пароля. При выборе режима “просмотр” пользователю сразу предоставляется возможность работы с программой в рамках функций, допустимых в режиме.


### Интерфейс
Пользовательский интерфейс “PhotoLife” будет состоять из фотографий и прикрепленной к ней таблице с такими характеристиками, как экспозиция, блеск, светлые участки, тени, контраст, яркость, точка черного, насыщенность, красочность, теплота, оттенок, резкость, четкость, виньетка и др. 
Также в режиме “редактирование” пользователь будет иметь доступ к таким функциям, как обрезка фотографий, зеркальный поворот, поворот фотографий, растягивание, наложение фильтров.

## Команда проекта:
[Shurub](https://github.com/igorshurub/PhotoLife/wiki/Shurub)

[Samsonov](https://github.com/igorshurub/PhotoLife/wiki/Samsonov)

[Zadnepryanskaya](https://github.com/igorshurub/PhotoLife/wiki/Zadnepryanskaya)

[Ekgardt](https://github.com/igorshurub/PhotoLife/wiki/Ekgardt)

[Kucher](https://github.com/igorshurub/PhotoLife/wiki/Kucher)

*У каждого участника есть отдельная роль, но над разработкой проекта будут работать все в полной мере и в создании кода программы будет участвовать каждый.

## Задачи

1. Сформировать команду.

2. Выбрать тему проекта.
	
3. Разработать техническую документацию.

4. Разработать сайт, посвященный проекту.
				
5. Разработать дальнейший план действий (поставить цели и задачи).

6. Разработать репозиторий проекта.

7. Создать UseCase диаграмму

8. Создать диаграмму классов

9. Создать docker

Далее задачи будут дополнены по ходу дальнейшего выполнения проекта.

## Документация

### Правила работы с репозиторием 

Укаждого из наших разработчиков 1,2,3 есть отдельная ветка, где они будут разрабатывать фрагменты программ, которые в дальнейшем будут переданы главному разработчику,который также является руководителем проекта, он, в свою очередь, добавит их в ветку develop, из которой фрагменты кода будут направлены в ветку realease branches тестировщикам. Тестировщики, проверив код, смогут либо отправить его в ветку master, либо отправить назад разработчикам для доработки этого кода. Данный процесс может повторяться несколько раз, пока проект не будет полностью готов. Документоведы для создания документов по проекту будут обращаться к веткам master и develop, а заказчику для контроля будет достаточно просматривать ветки: Документоведы и master. 


### Описание диаграммы Usecase для программы "Photolife"
При запуске программы “PhotoLife” пользователю будет предложен выбор режима работы: “просмотр” или “редактирование”. 
При выборе режима “просмотр” пользователю (на схеме — пользователь) сразу предоставляется возможность работы с программой в рамках функций, допустимых в режиме, т. е. локальный просмотр фотографий и их характеристик. 
В случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться (на схеме — авторизированный пользователь). Для хранения персональных данных авторизованных пользователей, а именно, логина и пароля, предусмотрена отдельная БД, которая непосредственно взаимодействует с БД, хранящей данные о фотографиях с их характеристиками. При редактировании файла (в режими "редактирование") помимо функций режима "просмотр" у авторизированного пользователя также есть возможность либо перезаписать исходную фотографию, изменив ее характеристики, либо сохранить ее в качестве новой фотографии в своем профиле и оставить исходную фотографию неизменной.  

### [Диаграмма структуры репозитория](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vxbk5s2FP41nmkfvAMS10dfSDKdbLKz7jRN36jN2sxg42I2tvvrK0ACIcQis%2BLi5oVFh%2Fs5n7%2Fv6BwlE7jYXz5G7nH3GG68YAKUzWUClxMAVFvX0Z%2FEcs0slm1khm3kb%2FBJhWHl%2F%2Btho4Ktr%2F7GO5VOjMMwiP1j2bgODwdvHZdsbhSF5%2FJpL2FQfurR3XoVw2rtBlXrN38T7%2FBXALOwf%2FL87Y48WTXs7MjeJSfjLznt3E14pkzQmcBFFIZxtre%2FLLwgcR7xS3bdh5qj%2BYtF3iEWuQD%2B9TRbAu%2FRPXz99rL%2F%2BPT3b19mUxydH27wij94slQmMyXZzrOtOVmqE4u2qOnWSe0g3ZqpxUq3M3Q%2F%2FHKn%2BEr8eDr7%2B8A9oNH8vPNjb3V018mhM4INfgcvir1L7cepucsQ1rxw78XRFZ2CL9Cwk6%2Fl4bkIGbCwbUeFCxjY6GKYbPM7F55EO9iZNzjWqDoWGAF67PwlRJ9E%2B8b45zUkB6an9BeQ%2BtA6XoqDaG%2Bb%2FkUutj9QIXHSLcycnj0BvXD2EHwJG4sofD1svOTtVW444HwX7wN8WCg49diqjZhVjphejZgKOBHrLGBm%2FwED9xww1Rw6YhYnYozjvMNmlogAGq0D93Ty18hBp9iN4qqZciFyU3T9Ew2UB50Mv9PHlolPlHx0xaPs%2Bd6mIikijkcvHr5Ga68Zo%2Bj9t95b9zP4gaQipXMCRWyRF7ix%2F6P8Dbzo4Sc8hX76A8E4AbAMFGAzAMg%2BE19FCxZ7IwZxOauTG2V%2BqNwIhda9UqcdkxNOFbjljmmPQLsb9aziuGv1HJ18kvSvTzqGI6Nj%2B82Y2SPTT1XtP2LaXUXMsssCag0eMtCdgl78mBJQNPpOFBPtF%2FKZDIh69q26tqDqEmQ3yq6q8OPfj%2B7m2GETtFt1N7%2Fwyty4QXdlqaoKu5FVeJusYpjjkgSAoszwttRacHRSq%2FVP3PrIiDuD3P1oLads03XIjLsO2QjEllcRGna62kak24otIfVmtdVF1VYbUm2nOqOSrae5U50R7vfPc2t0XWd%2BE3qpYIx2sjvKFXNOXS0hGZgSy5wS8NQ%2BX6bkk9lRgqZUdL6N8v9CrkFbiK0FuwFqXyNXZvdC%2Bzp5UWRZpC%2BEhlWK1Mlt8wuVX8eQbwClHHTIES%2Bo8hIOqHfFhLzCnQz1epytfneex6ZT5tv5IJNa6EPLFKemJSU4S%2BcP5%2FPXp7uOjqoNHR7ysJuzCGlzczrBUB5AnnBInpwT3WjOF0SL4mpNdaaffIFB0pRFiGi2wGq44Nz85lyh%2FBirh0wBcAqIybQ%2Fl2GkrCqlr1ZFgzPxt8viP7wEm4CV4CqL8Of8nUkwYQ3pLP%2FsfHZmKwcdnz%2FPviw%2BOauREX5TeaYcKhs%2BDM74nGpYe8YHNOWrgpRfnlUq72d8sjxEVr%2BzTsX7oXamogfZ6ZsotUOtJlUfTb8T8EqFUrKP0UNRvAkwKBZVQxIY2QygUt4YHoy8Imi%2FYDQHQ6NwkWxgZpSExinbNRFEozSstS3e8qq0U%2BVBUYzyPMqyjAb0EKiqFFAL2L4B1Scv8tH3e1EHMLQFYZi5a7AVSbJIEY6fFHnLGNuSYglpQABqOT4LYEuoD4iikXxqIxoH5cSfCYxtV2hywHgL7Q2BKbVm8Wxf1aUGfewaVNIgwys%2FS%2BGv%2Fw99Zf2Tn5a%2FZEENdrruRaPqkjOq8biguoVLqppJtyJ10opMO6GC9bOGipl7Omb%2FPOrFvyRVNim9RSYrN8iYLpaZHChWlqZJq5bBTlfGmFTXeVbpSTNd59GGTbdHFzbCIX23tSTSNxSekg9L38yyFU1tS99sV4OtgHdM3xpvvXnbKXnrhVMaimYBtnRm31A9QoMOZ%2BRE1EbeDVVZCiLz1nejULBmLg2FQCJxtclXmX58j%2FmqONTGRXiKLMJ7d3um5rfBZFW61kPzXZPa2QEtFpbcw8SrJq%2FqqZjOTLw0dumHKJA1ZuIF2bSua86UUUzPsaYoepk3DfNmAS5AiG4HGCA2FuY7LrILJ5Zw0AXROoMqjaVHYZ5lcgOTlBHfDU80LP67jez04j8tgc5%2F)

### [UseCase диаграмма](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5VvbcqM4EP0aV808JIXETTz6mtmq2a1UZbcy8zSFsWKzwcaFSeLs16%2BEJJCEwI4DiTOZBwY1rQvqc1rdTTywx%2Bv9VRZuV3%2BmC5wMoLXYD%2BzJAELgIEj%2Bo5JnJkEOFyyzeMGVKsFN%2FB%2FmQotLH%2BIF3imKeZomebxVhVG62eAoV2RhlqVPqtpdmqizbsMlrgluojCpS2%2FjRb7iUuAF1YNvOF6u%2BNQIeuzBPIzul1n6sOHzDaB9V%2Fxjj9ehGIu%2F6G4VLtInSWRPB%2FY4S9Oc3a33Y5zQvRXbxvrNGp6W687wJj%2Bmwwz8%2B3hrpd%2B%2Fxf%2BMbqyLv%2Ba%2F4NUF8tkwj2HygMV7eAkZcDTPyN2S3v1ekt023JSyiTUIIL2OUHEdDiZggJhkWtyTTbVoczgRCuRqF1eLK9B7h3fkkxAzKPMwBOTPAnUFbjC1jEUeP63iHN9sw4g%2BfSI8I7JVvk5IC5DbuzhJxmmSZkVfgjLsRRF9kzxL77H0ZOEHc4sOGCbxckNkGcPtqI4VDp9HnOV4L4k4dq5wusZ59kxU%2BFPP5zjmPLcd3n6qWOMgLltJhIEWF4acqcty7Aqt5IYD9iXgdergpQZlFimMO3IlswJJEgizAmFKch1LatPiOpHuYbdWRBE2W3GOXMfty4rIVawILIMVPddgRdibFd1P54I%2BuIRyDAmOEcIw2sw4owJGNru4%2BoJyzJN2yJ%2BFi9HCMfEHwbntef3wxw40L1inD%2FQNTtD2eqOP93noUwHPVk5oBkLu0JEEP0vcE2XQLfxCjO6M7tuLEJ7f9QM%2FAC9V%2F22DOgBtEwB7PIXtzwPAfqHtS6GII4UfLGKZSYieiadluDKUItLSE8uBEJKUkVDrkBAYEI%2FsmwgReL4d9uSPa4SABj64%2FqUpokF9McIBdUZU5oCGFKNKQHzJQJYSfFbYmEjWHynR7GgmdSkP53JYbahyGa6ir6OCJK5bevuwToZRTq06ogaKSQ79PZzj5DrdxXmcUsvO0zxP15LCkJs8TzX0dGF7pJ3FBl%2FoGVwh6M0VOoZQlhr%2BM1mlLOxwqxjSxDc2iiFAokYpXGFAUkgWOZBNdiXWWRLHmOcNDB6Wu%2BkmWrpCTWH%2BZUdkVXLZL5J0KoVIiC8KCiejzG3V%2FAxfx9cPgzek1yXQuwPOUFN7a8BNxRSOdM5AFR3y1KUmkhbgikFABR9F7tZAZKlVNPlwY9FHuYyy3iZXXxhC6%2BHSB8UicN8bi25DiWymEr%2BMDMcqXMr652lIkiMTdCqGpPpBO5J0lJDtibc7fDiS7cDyDvQuoVZa8%2BrGLwEhW7%2B3ONQ9qrL2u8KB2rUeWY%2Blc3NSu0elF%2F0irVKuCTd5bfNAX3tA%2BSu3%2Fz1JooWGZaVMZgiCpmStRw8ZGEiib9JmMaSfGkkrSsLdLo7UvSFbkj3%2F4Glz0fhJG%2BRFeHOylx9OnkVrH%2BdFt0vf5U3WEfBW1Y825G7XOIvJBuCMyxrNs0sfsggfka3mYbbE%2BRHuBC%2BUL6p1c0vmNPk7IctwEubxo%2Fod1mRfPsN1GpN3q0qxlhb46V8o2JvzXlD6MKoN5Gh5ZJmyiIHYztQGIpAInyW1LVXYNS%2B4fHFtwRV62YgVlss9PR3enqEW8WJ4dwfTiikVOX4q3DAz5RXwdo%2BFt3NW8HZsDZXBmcNbn8e1WpflWqBFvR8y%2BKZSdTMZNukGH%2BPowSE3T1s1JnBSAYlRZ%2Bn2Rf3kTHhhazmWc6rb99wDA3XFC6jNA9qJUdNH7fp%2Bu35PTGrIK6FUjJBj5jJtsKRQ2ZMi0zGPWKvylFaYsmux81hcixnfM7DVLAANaT%2BALZToPKj1TZnfyae%2Bcui3u6im4%2F1wKGzykad7N4HPw97tvIJaz%2Bno1NcOY78f36bNErR7KuC0qffkqEx%2FHtEJEw4c1h%2BPCeCsmAD09E4vkx3LBKCnXfabcEH8xU%2FjsrxW%2FX7YgF6WDRoC4FMOhbY8EMjkOCmQPp0aIrI9TA3%2FrKjhaamhrccRR1NDJ1ktIumIG4FO5gPJIdCPihd3OHgW1TocnKFhr5o6BEGr%2FqsJfj%2Fe%2FPobTmYX1qMzyvw%2FbhM8veiK33JWWnH9DY86jWqnEdw9tvbDCP5efHa1o%2BD0lFZPRPSqeUd0rjkg%2FacnB%2FTFuk6kAmlWP5th6tVvk%2Bzp%2Fw%3D%3D)

### [Docker](https://hub.docker.com/repository/docker/photolife/first_docker)

