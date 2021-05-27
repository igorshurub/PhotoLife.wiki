# PhotoLife


## Информация о проекте


### Режимы
Разработанная нами программа “PhotoLife” будет работать в двух режимах: “просмотр” и “редактирование”. Отличие между ними состоит в том, что пользователю в режиме “просмотр” будет разрешено просматривать фотографии и их характеристики,в свою очередь, в режиме “редактирование”  существует возможность пользоваться не только всеми функциями режима “просмотр”, но и дополнительно изменять характеристики фотографий, например, повысить контрастность, изменить яркость.


### Авторизация
При запуске программы “PhotoLife” пользователю будет предложен выбор режима работы: “просмотр” или “редактирование”. От выбора пользователя будет зависеть “дальнейшее развитие событий”, то есть в случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться (или зарегистрироваться). Авторизация происходит с помощью введения пользователем логина и пароля, удовлетворяющим требования к безопасности надежного пароля. При выборе режима “просмотр” пользователю сразу предоставляется возможность работы с программой в рамках функций, допустимых в режиме.


### Интерфейс
Пользовательский интерфейс “PhotoLife” будет состоять из фотографий и прикрепленной к ней таблице характеристиками.
Также в режиме “редактирование” пользователь будет иметь доступ к таким функциям, как изменение яркости и контрастности фото.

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

4. Разработать wiki, посвященный проекту.
				
5. Разработать дальнейший план действий (поставить цели и задачи).

6. Разработать репозиторий проекта.

7. Создать UseCase диаграмму

8. Создать диаграмму классов

9. Создать docker

10. Создать Qt интерфейс

11. Создать TCP сервер Qt

12. Создать TCP клиент Qt

13. Создать базу данных

14. Интегрировать БД

15. Написать ТЗ

16. Написать документацию разработчика (комментарии на каждые 10 строк)

17. Написать документ "Стратегия тестирования"

18. Написать документацию пользователя

19. Создать блок-схемы алгоритмов

20. Интегрировать сервер в Docker

21. Написать Unit Test

Далее задачи будут дополнены по ходу дальнейшего выполнения проекта.

## Документация

### Правила работы с репозиторием 

Наши разработчики, т.е. вся наша команда будут участвовать в разработке проекта, разрабатывать код мы планируем все вместе, чтобы быстрее разрешать проблемы, которые могут у нас возникнуть при разработке кода, поэтому мы не видим смысла создавать в репозитории папку для каждого разработчика, т.к. планируем работать все вместе одновременно. Тестировщики, проверив код, смогут либо отправить его в ветку master, либо отправить назад разработчикам для доработки этого кода. Данный процесс может повторяться несколько раз, пока проект не будет полностью готов. Документоведы для создания документов по проекту будут обращаться к веткам master и develop, а заказчику для контроля будет достаточно просматривать ветки: Документоведы и master. 


### Описание диаграммы Usecase для программы "Photolife"
При запуске программы “PhotoLife” пользователю будет предложен выбор режима работы: “просмотр” или “редактирование”. 

При выборе режима “просмотр” пользователю (на схеме — пользователь) сразу предоставляется возможность работы с программой в рамках функций, допустимых в режиме, т. е. локальный просмотр фотографий и их характеристик. 

В случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться (на схеме — авторизированный пользователь). Для хранения персональных данных авторизованных пользователей, а именно, логина и пароля, предусмотрена отдельная БД, которая непосредственно взаимодействует с БД, хранящей данные о фотографиях с их характеристиками. При редактировании файла (в режими "редактирование") помимо функций режима "просмотр" у авторизированного пользователя также есть  возможность изменить характеристики фотографии.

### [Диаграмма структуры репозитория](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vxbk5s2FP41nmkfvAMS10dfSDKdbLKz7jRN36jN2sxg42I2tvvrK0ACIcQis%2BLi5oVFh%2Fs5n7%2Fv6BwlE7jYXz5G7nH3GG68YAKUzWUClxMAVFvX0Z%2FEcs0slm1khm3kb%2FBJhWHl%2F%2Btho4Ktr%2F7GO5VOjMMwiP1j2bgODwdvHZdsbhSF5%2FJpL2FQfurR3XoVw2rtBlXrN38T7%2FBXALOwf%2FL87Y48WTXs7MjeJSfjLznt3E14pkzQmcBFFIZxtre%2FLLwgcR7xS3bdh5qj%2BYtF3iEWuQD%2B9TRbAu%2FRPXz99rL%2F%2BPT3b19mUxydH27wij94slQmMyXZzrOtOVmqE4u2qOnWSe0g3ZqpxUq3M3Q%2F%2FHKn%2BEr8eDr7%2B8A9oNH8vPNjb3V018mhM4INfgcvir1L7cepucsQ1rxw78XRFZ2CL9Cwk6%2Fl4bkIGbCwbUeFCxjY6GKYbPM7F55EO9iZNzjWqDoWGAF67PwlRJ9E%2B8b45zUkB6an9BeQ%2BtA6XoqDaG%2Bb%2FkUutj9QIXHSLcycnj0BvXD2EHwJG4sofD1svOTtVW444HwX7wN8WCg49diqjZhVjphejZgKOBHrLGBm%2FwED9xww1Rw6YhYnYozjvMNmlogAGq0D93Ty18hBp9iN4qqZciFyU3T9Ew2UB50Mv9PHlolPlHx0xaPs%2Bd6mIikijkcvHr5Ga68Zo%2Bj9t95b9zP4gaQipXMCRWyRF7ix%2F6P8Dbzo4Sc8hX76A8E4AbAMFGAzAMg%2BE19FCxZ7IwZxOauTG2V%2BqNwIhda9UqcdkxNOFbjljmmPQLsb9aziuGv1HJ18kvSvTzqGI6Nj%2B82Y2SPTT1XtP2LaXUXMsssCag0eMtCdgl78mBJQNPpOFBPtF%2FKZDIh69q26tqDqEmQ3yq6q8OPfj%2B7m2GETtFt1N7%2Fwyty4QXdlqaoKu5FVeJusYpjjkgSAoszwttRacHRSq%2FVP3PrIiDuD3P1oLads03XIjLsO2QjEllcRGna62kak24otIfVmtdVF1VYbUm2nOqOSrae5U50R7vfPc2t0XWd%2BE3qpYIx2sjvKFXNOXS0hGZgSy5wS8NQ%2BX6bkk9lRgqZUdL6N8v9CrkFbiK0FuwFqXyNXZvdC%2Bzp5UWRZpC%2BEhlWK1Mlt8wuVX8eQbwClHHTIES%2Bo8hIOqHfFhLzCnQz1epytfneex6ZT5tv5IJNa6EPLFKemJSU4S%2BcP5%2FPXp7uOjqoNHR7ysJuzCGlzczrBUB5AnnBInpwT3WjOF0SL4mpNdaaffIFB0pRFiGi2wGq44Nz85lyh%2FBirh0wBcAqIybQ%2Fl2GkrCqlr1ZFgzPxt8viP7wEm4CV4CqL8Of8nUkwYQ3pLP%2FsfHZmKwcdnz%2FPviw%2BOauREX5TeaYcKhs%2BDM74nGpYe8YHNOWrgpRfnlUq72d8sjxEVr%2BzTsX7oXamogfZ6ZsotUOtJlUfTb8T8EqFUrKP0UNRvAkwKBZVQxIY2QygUt4YHoy8Imi%2FYDQHQ6NwkWxgZpSExinbNRFEozSstS3e8qq0U%2BVBUYzyPMqyjAb0EKiqFFAL2L4B1Scv8tH3e1EHMLQFYZi5a7AVSbJIEY6fFHnLGNuSYglpQABqOT4LYEuoD4iikXxqIxoH5cSfCYxtV2hywHgL7Q2BKbVm8Wxf1aUGfewaVNIgwys%2FS%2BGv%2Fw99Zf2Tn5a%2FZEENdrruRaPqkjOq8biguoVLqppJtyJ10opMO6GC9bOGipl7Omb%2FPOrFvyRVNim9RSYrN8iYLpaZHChWlqZJq5bBTlfGmFTXeVbpSTNd59GGTbdHFzbCIX23tSTSNxSekg9L38yyFU1tS99sV4OtgHdM3xpvvXnbKXnrhVMaimYBtnRm31A9QoMOZ%2BRE1EbeDVVZCiLz1nejULBmLg2FQCJxtclXmX58j%2FmqONTGRXiKLMJ7d3um5rfBZFW61kPzXZPa2QEtFpbcw8SrJq%2FqqZjOTLw0dumHKJA1ZuIF2bSua86UUUzPsaYoepk3DfNmAS5AiG4HGCA2FuY7LrILJ5Zw0AXROoMqjaVHYZ5lcgOTlBHfDU80LP67jez04j8tgc5%2F)

### [UseCase диаграмма](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vtbk5s2FP41nmkfdgcJBOLR16TTpJPptk3zlMFYa9Ng42L24v76SpYEkpDB64WsN5sHIh0dXdD5vqNzxHrgjteP7%2FJou%2FqYLUg6gM7iceBOBhAC34f0PybZc0kgBcs8WQilSnCT%2FEeE0BHSu2RBdppikWVpkWx1YZxtNiQuNFmU59mDrnabpfqs22hJaoKbOErr0s%2FJolgJKfDDquE9SZYrMTWGPm%2BYR%2FG3ZZ7dbcR8A%2BjeHv7x5nUkxxIvultFi%2BxBEbnTgTvOs6zgpfXjmKRsb%2BW28X6zI63lunOyKU7pMAP%2F3H92sg%2Fvkz9HN87Vb%2FOv8N0VDvgw91F6R%2BR7%2BCkdcDTPaWnJSj%2BWZLeNNqVs4gxCyJ4jfHgOBxMwwFwyPZTppjqsOpxIBfp0D09HKLCyJzqKSagZtHk4Aoq9RN0BN4RZxqHND6ukIDfbKGatD5RnVLYq1imtAVq8TdJ0nKVZfuhLUUb8OGZvUuTZN6K0LIJw7rABozRZbqgs57gd1bEi4HNP8oI8KiKBnXckW5Mi31MV0eoHwTXinQTTXU8g%2B6HijYeFbKVQBjpCGAmuLsvRK7zSgoDsU%2BDr1eHLTMptcjDvCCmGBYoklIYF0pj0OVbUpofnRCnDbu2IY2K34xwjD%2FVlR6xbETgWK%2FrIYkXYmxXRm3NCr1zCOIYlxyhhOG1mglEhJ5t7eAaSctyXdsifBSJ44dn4g%2BHc9f1%2B%2BOOGju4F6%2FSBgcUJun5v9PHfDn0q4LnaGc1BKBw6VuDnyDJVBt3CLyL41uq%2B%2FRiT%2BW0%2F8APQPIVBHYCuDYA9nsLu2wFgv9AOlFDEU8IPHrHMFETPZGsZrgyVmLT0xGoghBVlLNU6JAQB1CMHNkKEfuBGPfnjGiGghQ%2BojF01RuC%2BGOGBOiMqc0BLklGlIIFiIEcLPitsTBTrj7RodjRTupSHczmsMVS5DKTpm6igqeuWFe%2FW6TAumFVHzEAJzaI%2FRHOSfsp2SZFkzLLzrCiytaIwFCYvMgM9XdgeG2exxRf6FlcIenOFniWUZYZ%2FS1Ypr3aEVSxp4nc2ijVAitbs1Tfz3VZ436HKMFBznL5ohTpZhaM96Ic0HeVRCNVHCoMdha%2Fci4cWby1c%2FjGKI6mmeZHrjoiv5cU%2FKdKpEm5hsahyD7S5nZrPEuv4%2BdVgFweGR8EvDl7rDd3rBe9UTuEp5x%2FUkaZOXWpiZQFIDgKUN1LlqAZIRwZJfDr10OVRUbmM8iZQvRXiaH%2BlKAbopVGMjlzUzXSXUcanYx0c5T3sebhR4yN8LmKc6hajGTcmSuj2JNsdaY%2BnO7C8B%2F1riFqNX8pU6%2FcWDaOT7vd%2BVDgwu9bj%2B7Fy4k5qZaz4zG6x%2BcxNe0loG2Flecum4hpDW6LXo18LLdA2N2mzGLIPlbQWp9Ful8T63tAtyfd%2Fi5T7UPnCKvRFRHXyqDZO9rL2mBSHbtcBElXeEYha1Y9V1G6fSJ7QDSC5kB01zy67y2NyQqZbRPmSFCc4AbLQvsfWza2Y0%2BalpCwnaVQk9%2FpXXJt9xQyfsoS%2BW3WN6xiBnvl1g7%2B56AWVz6rGQJ6Rg5bpjhyI70xtIAqJaK%2BobZnC7viCyxc3Flyhl49YYbnc0%2FPh7VvuMZ4M7%2B5gWjGlIscXjRt2pjwD3uhUeHsXBW%2FPNVAZXji8zXmQ07gs5IAG9X7IENiuuY%2BTYZNtyCmOHrS5eVarMUGQCiiMuki3L%2B9eLoQXrpEZeee6fR%2B1DNQVL6AxD2gmRk0fN%2BsHzfo9MelINgiVCwOghKhlsO8okbKvRKZj%2FXrDSCPqgW3ZZSxmfMnA1rAAtOVrsIESnQe1gS1fO%2FvU1w79Zhd17HhvD4VtPvJ87ybx2e7dLiuo9b2OTn3jMA768W3GLGGzpwJek3pPjsr25aATJrQc1q%2BPCeCimADM9M683DqVCcBMu9zvwgX510JHl%2BU36vfDBvy0bNASAJ9zKDTlgUAlx1mB9PnUkJFtOzWCi6KGb6SGrhlHnEwNk2S1iKQjboQmmVuSQ2AeFU%2Fu0HoW1Tq0znBkr451CMNG%2FWcT%2FNt48%2FUPOJldOffeKA9%2B%2BZyS6VVX%2FFaz0orrF37UoVOvei6Mz8g4Cs5Pac1ExLw174jONQdk%2FnClRV%2BuqysqrN5PPu7D4Pfl7b%2BLuZ%2F8ul2N%2F7p62l1Py70%2B%2BySnQbuzO5%2Fms%2FMZZDg57rssMnhmXGRi%2BFQyIPNr04lnWzv%2BaLX60RdXr35Z507%2FBw%3D%3D)

### [Диаграмма классов](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7VxbU%2BO4Ev41VMFUQfmayyMEdpezMEMmzO7wRCm2SLw4VrAdIPOwv%2F20LPkmyY4T7JnaKldxieTWxeqv21%2Br5RyZk9X77yFaL2%2BJi%2F0jQ3Pfj8zLI8PQx8YQ%2FtGaLasZaRarWISey4Xyipn3A%2FNKjdduPBdHJcGYED%2F21uVKhwQBduJSHQpD8lYWeyJ%2BedQ1WmCpYuYgX67923PjJb%2BL9LZo%2FR%2FYWyzTkfXBmF1ZoVSY30m0RC55K1SZV0fmJCQkZp9W7xPs08VL14W1%2B63iajaxEAdxkwZPk5tnPbw2%2FrkJ%2Fzr%2FfvVyef%2Fw5dTis31F%2Fobf8S3ygr%2B9gM6VzTveposRvXkrHwVQungiQTzjV3QoI99bBPDZgdngECpecRh7sI7n%2FEJM1lDrLD3fvUFbsqFzjmLkPKeliyUJvR%2FQLfJ5n3A5jDkkjEFJYkZbQrUGtSGOQOYuXQhdqLpF7yXBGxTFvMIhvo%2FWkTfPbmOFwoUXXJA4JisuJK8zX3p6h%2Fi9UMXX%2FXdMVjgOtyDCrw44BLgN6ENefssRZVi8bllEUyqIOIoXWde5ouED1%2FUeerc1Se%2BnUCTB43oTLS82cP%2FBo%2BN7zjN2j0%2BOzHMqS6BL0INh6nRdZHmjQYuNB3%2Fg6rdrKmKe52j7JEh%2B80QJqPxE25fELj3kk8Uj%2FHoBFUAbWNKyyF8efvOCBb36Ch8lWIMW4wRuIXnGE%2BITwO9lQBjOPd8XqlKo%2B%2FgprgR6tEYOjHmTyFxaec1Xrl5aRaDtk584haXnujigICUxihFDJL2BNfGCOFG%2FfQE%2FoLeJdmYf2TDxCZT1vAw%2FVDyMJySAe4Flo%2BNggPsbppBXILneJ%2BzGNwc0Xe4meB5bXcFZl%2BAsadn3Eu0xLae%2BXD9IxStQlo9znd5TlV%2Be6pLeTVnvpkLHPppj%2F45EXuwR2n%2FIZAXd%2FzL16kZDfzXqSr2GQr1wv1ruG46noNIFjqmR8yWgfgZEtWDj%2B%2Bs4PCl4Bdb630Lzk94rtA%2BbUTPYWEZXuBlKuCk%2FLnp%2B0wq%2FscZlgmPYCocxVmjeMGtUz4f7CrQeBQu4hWw82xQI1UAeT9dU4w3KwyEflBmgGF%2BQTeBGEuCyW%2F0ABkdVTOvLczOGNUGBg%2F0GspT6UATh4%2BksDhnjAaBTl2BoedUaRVF1J5FP4kdK%2FlhARQesGTKRDjFyt8nfXZIRDtzHmMD%2FENBVmOYKRxGEUjuau15UmFZjjlm0eZFlXrnw0GXcEMNH4er03lnPCCx78lwBDYCNPEa8ovA06R8ddY%2BOzA1%2FiFCq%2FIdud8Yo5cC4Z5St6VcfNXxA6F0FwAM5AGaksOgsmpDKxAnh9zV4Z3AfE%2BPoXJOJZqnTk6S%2BINI7ku6ANm4ItM446FB%2B%2Ft9u6WMleQSmgOmJaCtEVNetEjEcaLL6TRUx7G6nbah6kFyk3IKBANwL5UCFCsGBML70CHqKNxFzOdSGRLHpLVpDpU%2BVnFyflAkMXFswc9Nmk4TMRL3LqXc5mfl%2BhLsoIdcZdRmpHm09dWlJvQrmolRvV3thI3mrk0YqhWfK8fTL%2FB%2BaCzuYtZwmm2OFHk%2BEiyzoSoKyz%2FhtwmIyUFcpKFP1WmjIHNBls5Cu0I5N6Wt1tNm7tNYxL2%2FkqTHfAonaPN%2B%2BfXl6jG%2Fnpxvj9Pv84uXHn6fy%2Fm%2BW0%2BmZUyvMyRS28BQ7eJaujMBbcHRKnZtKP5dmBQs5PTklCAZ2gSK6YfjJnYtbOrMX%2F57aX3pW4dOKfkj3mCabkK7ineccTxOJ68CFFaR8C%2F7X7E%2FheLNOGhw71DyPijtuIItWFFuJ4X9GK8z25ATJGy8pZdJL8HE4rNyrS%2FyrE2IU42%2FXlb6wd4uyddT6mI8QPaWJjFogesoZWz3P60y5ut7QAXbl%2FuyKsJE7vta2ptL%2B%2BgRo%2BxCSaZMSQlYLew%2FKKQ8kDGXpjp42tZP5HJVp01CRicyOf5UykeOulC7nvFU5MQ4EMR0mUKcSgahhT7Kgt0oOVlIPNL1OPqvCwdWjT5ckwFFhV0stGKF4EyL2rKiT3I%2FEqXpwlihY4GTSNx6b3HGym8bWdI%2Fms2zOOzroPW%2Bd5x00tsqa9KHKCHWzK2omb%2Fr31Kwt7apOeyjV2xU1q9rR5z61NWqW9iclDOnVzHGmkR%2FzMDykFPMHuSNqIo3jm6x3JpiNVuf9staS38vH390%2BG2qSOFJ3%2Fxmkm4XZoOWeaifTe%2BKWbVVxBlDpilMP2bq1poxbTMCy%2FeeeCbf1jsOwzIRt1aHhoUrzg66YsK5OlVQlU3vTrzP9zIw%2BxMJUABAPZbanfzlt0LOw1tSbHsrfpd6uWJguJwjY4z%2BjVftnRWWaJaRBFRL1SVCVdEXms1KejT7DQXXGsywqJ0d739Yu%2BFUhiPLhpnX1cDMa7P4DYs7pO7BQIutkraHmN89PyQeUOPUAVwnUI15lV969%2BDvVx9nQ5sUHrh76%2BfK9WNimhQBujLWy0%2BJD8VreLCml7SrZR0Q2ocPvpfalFCBRNODauXmL3dLbvrJ6iy8QpDoOsQ%2FRwisuTa3mhYU7wuIMDqQslSq%2BHJF2we6St8pRIXWU7R1XdcRWQeoIIIC2BTFuX9UTtoRxtNpp2WO7Rhw%2BsPEPfalCrU5VdqR18OtF5J%2FZzbB%2Fqp1pSYc5%2FM%2BMobHDBJLSHQ49WBkaWnzQLmw13suGUvO6yn%2FMMNLbzYin2YlhmMKETX28l8EK8h82jfFivt7cTsff%2F3xbf7s1Vw%2FbF6Q4KpPv6fehbjunjDVNLyvWVNAB5Qv9bWR9lGpXn5ahji9Vf0II54T4Qr4CljEmId4l5vgkKgspTsGw0yhJgkjdT7LLRpNItKc5BSXfd9PoQZ2epcYNLLv11%2FLbOKCinHF%2FQKU75aoOqHT1Ur5yxlUHVDIfUR1wa2ICRAxl5%2B7LBofbwguiMV6taatpxGuEFjyUviclF6UOlZnLSf7%2BWxTv38r6WdBt%2BMUAwxZyAsopywdj6sKHuU8oO2EERqwsBxWJSKFcjCoOjI7V0cjQtOrjESgcFE%2FUncUtRg91UPgVYbatCdHE6MBoYjDY0VFL0YSuG2UWqZujVsODz7Ngcf7H68t2OP8f%2Bvow3V6N7NMGX5RTQL7joyjyHBH7ebUS3%2BXgdwzWfnDwKwWwCvS2EdPaCu9jtxTmCngaiFuCjcNcoSPL7Gj%2FRxxHH3aPy%2F088mG4BChaAjZHg0Owme%2BOWgOz4Jb1M00bHeiWmyB9577PSGES1eTtl1mEsME4EoHc1CLGwtbjqKsdUWHjR9eG9XuievatjxUtujEi%2Behna0aUkhBAuFVGvD3YG%2FFFKjQQLHJsdfu02Ml1hv8FExoJJjQ81IRGwntfg87Yjlm21bHxM9iOKkdcbRH75glyGBsHUXoNrMko0fq83PXzozanvjOfNtgJ%2FtZ4vXDCfiBuoTZF%2BtDa0VFLSLetMtDTG%2BgW6D8lG7xPQqxFVvMTc1LZFztn3PdQvyoeh9OFfbiW0CaOY9rmR9AGxfwbqZl4%2Fr3e5tX%2FAQ%3D%3D)

### [Docker g++](https://hub.docker.com/repository/docker/photolife/first_docker)

### [Блок схемы алгоритмов](https://github.com/igorshurub/PhotoLife/blob/master/%D0%B1%D0%BB%D0%BE%D0%BA-%D1%81%D1%85%D0%B5%D0%BC%D1%8B%20%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%D0%BE%D0%B2.docx)

### [ТЗ](https://github.com/igorshurub/PhotoLife/blob/master/%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5%20%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5.docx)

### [Рук-во пользователя](https://github.com/igorshurub/PhotoLife/blob/master/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE%20%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F.docx)

### [Сервер Docker](https://hub.docker.com/repository/docker/photolife/server_photolife)

### [Документация разработчика](https://drive.google.com/drive/folders/1roPdh-ytH58z4yB4UPjt9UCND6qnQovR)
