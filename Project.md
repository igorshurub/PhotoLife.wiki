# PhotoLife


## Информация о проекте


### Режимы
Разработанная нами программа “PhotoLife” будет работать в двух режимах: “просмотр” и “редактирование”. Отличие между ними состоит в том, что пользователю в режиме “просмотр” будет разрешено просматривать фотографии и их характеристики,в свою очередь, в режиме “редактирование”  существует возможность пользоваться не только всеми функциями режима “просмотр”, но и дополнительно изменять характеристики фотографий, например, повысить контрастность, изменить яркость.


### Авторизация
При запуске программы “PhotoLife” пользователю будет предложен выбор режима работы: “просмотр” или “редактирование”. От выбора пользователя будет зависеть “дальнейшее развитие событий”, то есть в случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться. Авторизация происходит с помощью введения пользователем логина и пароля. При выборе режима “просмотр” или "редактирование" пользователю сразу предоставляется возможность работы с программой в рамках функций, допустимых в режиме.


### Интерфейс
Пользовательский интерфейс “PhotoLife” будет состоять из фотографий и прикрепленной к ней таблице характеристиками.
Также в режиме “редактирование” пользователь будет иметь доступ к таким функциям, как изменение яркости и контрастности фото в режиме редактирования.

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

В случае выбора пользователем режима “редактирование”, ему будет необходимо авторизоваться (на схеме — авторизированный пользователь). Для хранения персональных данных авторизованных пользователей, а именно, логина и пароля, предусмотрена отдельная БД, которая непосредственно взаимодействует с БД, хранящей данные о фотографиях с их характеристиками. При редактировании фото (в режими "редактирование") помимо функций режима "просмотр" у авторизированного пользователя также есть  возможность изменить характеристики фотографии.

### [Диаграмма структуры репозитория](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vxbk5s2FP41nmkfvAMS10dfSDKdbLKz7jRN36jN2sxg42I2tvvrK0ACIcQis%2BLi5oVFh%2Fs5n7%2Fv6BwlE7jYXz5G7nH3GG68YAKUzWUClxMAVFvX0Z%2FEcs0slm1khm3kb%2FBJhWHl%2F%2Btho4Ktr%2F7GO5VOjMMwiP1j2bgODwdvHZdsbhSF5%2FJpL2FQfurR3XoVw2rtBlXrN38T7%2FBXALOwf%2FL87Y48WTXs7MjeJSfjLznt3E14pkzQmcBFFIZxtre%2FLLwgcR7xS3bdh5qj%2BYtF3iEWuQD%2B9TRbAu%2FRPXz99rL%2F%2BPT3b19mUxydH27wij94slQmMyXZzrOtOVmqE4u2qOnWSe0g3ZqpxUq3M3Q%2F%2FHKn%2BEr8eDr7%2B8A9oNH8vPNjb3V018mhM4INfgcvir1L7cepucsQ1rxw78XRFZ2CL9Cwk6%2Fl4bkIGbCwbUeFCxjY6GKYbPM7F55EO9iZNzjWqDoWGAF67PwlRJ9E%2B8b45zUkB6an9BeQ%2BtA6XoqDaG%2Bb%2FkUutj9QIXHSLcycnj0BvXD2EHwJG4sofD1svOTtVW444HwX7wN8WCg49diqjZhVjphejZgKOBHrLGBm%2FwED9xww1Rw6YhYnYozjvMNmlogAGq0D93Ty18hBp9iN4qqZciFyU3T9Ew2UB50Mv9PHlolPlHx0xaPs%2Bd6mIikijkcvHr5Ga68Zo%2Bj9t95b9zP4gaQipXMCRWyRF7ix%2F6P8Dbzo4Sc8hX76A8E4AbAMFGAzAMg%2BE19FCxZ7IwZxOauTG2V%2BqNwIhda9UqcdkxNOFbjljmmPQLsb9aziuGv1HJ18kvSvTzqGI6Nj%2B82Y2SPTT1XtP2LaXUXMsssCag0eMtCdgl78mBJQNPpOFBPtF%2FKZDIh69q26tqDqEmQ3yq6q8OPfj%2B7m2GETtFt1N7%2Fwyty4QXdlqaoKu5FVeJusYpjjkgSAoszwttRacHRSq%2FVP3PrIiDuD3P1oLads03XIjLsO2QjEllcRGna62kak24otIfVmtdVF1VYbUm2nOqOSrae5U50R7vfPc2t0XWd%2BE3qpYIx2sjvKFXNOXS0hGZgSy5wS8NQ%2BX6bkk9lRgqZUdL6N8v9CrkFbiK0FuwFqXyNXZvdC%2Bzp5UWRZpC%2BEhlWK1Mlt8wuVX8eQbwClHHTIES%2Bo8hIOqHfFhLzCnQz1epytfneex6ZT5tv5IJNa6EPLFKemJSU4S%2BcP5%2FPXp7uOjqoNHR7ysJuzCGlzczrBUB5AnnBInpwT3WjOF0SL4mpNdaaffIFB0pRFiGi2wGq44Nz85lyh%2FBirh0wBcAqIybQ%2Fl2GkrCqlr1ZFgzPxt8viP7wEm4CV4CqL8Of8nUkwYQ3pLP%2FsfHZmKwcdnz%2FPviw%2BOauREX5TeaYcKhs%2BDM74nGpYe8YHNOWrgpRfnlUq72d8sjxEVr%2BzTsX7oXamogfZ6ZsotUOtJlUfTb8T8EqFUrKP0UNRvAkwKBZVQxIY2QygUt4YHoy8Imi%2FYDQHQ6NwkWxgZpSExinbNRFEozSstS3e8qq0U%2BVBUYzyPMqyjAb0EKiqFFAL2L4B1Scv8tH3e1EHMLQFYZi5a7AVSbJIEY6fFHnLGNuSYglpQABqOT4LYEuoD4iikXxqIxoH5cSfCYxtV2hywHgL7Q2BKbVm8Wxf1aUGfewaVNIgwys%2FS%2BGv%2Fw99Zf2Tn5a%2FZEENdrruRaPqkjOq8biguoVLqppJtyJ10opMO6GC9bOGipl7Omb%2FPOrFvyRVNim9RSYrN8iYLpaZHChWlqZJq5bBTlfGmFTXeVbpSTNd59GGTbdHFzbCIX23tSTSNxSekg9L38yyFU1tS99sV4OtgHdM3xpvvXnbKXnrhVMaimYBtnRm31A9QoMOZ%2BRE1EbeDVVZCiLz1nejULBmLg2FQCJxtclXmX58j%2FmqONTGRXiKLMJ7d3um5rfBZFW61kPzXZPa2QEtFpbcw8SrJq%2FqqZjOTLw0dumHKJA1ZuIF2bSua86UUUzPsaYoepk3DfNmAS5AiG4HGCA2FuY7LrILJ5Zw0AXROoMqjaVHYZ5lcgOTlBHfDU80LP67jez04j8tgc5%2F)

### [UseCase диаграмма](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R5Vtbk5s2FP41nmkfdgcJBOLR16TTpJPptk3zlMFYa9Ng42L24v76SpYEkpDB64WsN5sHIh0dXdD5vqNzxHrgjteP7%2FJou%2FqYLUg6gM7iceBOBhAC34f0PybZc0kgBcs8WQilSnCT%2FEeE0BHSu2RBdppikWVpkWx1YZxtNiQuNFmU59mDrnabpfqs22hJaoKbOErr0s%2FJolgJKfDDquE9SZYrMTWGPm%2BYR%2FG3ZZ7dbcR8A%2BjeHv7x5nUkxxIvultFi%2BxBEbnTgTvOs6zgpfXjmKRsb%2BW28X6zI63lunOyKU7pMAP%2F3H92sg%2Fvkz9HN87Vb%2FOv8N0VDvgw91F6R%2BR7%2BCkdcDTPaWnJSj%2BWZLeNNqVs4gxCyJ4jfHgOBxMwwFwyPZTppjqsOpxIBfp0D09HKLCyJzqKSagZtHk4Aoq9RN0BN4RZxqHND6ukIDfbKGatD5RnVLYq1imtAVq8TdJ0nKVZfuhLUUb8OGZvUuTZN6K0LIJw7rABozRZbqgs57gd1bEi4HNP8oI8KiKBnXckW5Mi31MV0eoHwTXinQTTXU8g%2B6HijYeFbKVQBjpCGAmuLsvRK7zSgoDsU%2BDr1eHLTMptcjDvCCmGBYoklIYF0pj0OVbUpofnRCnDbu2IY2K34xwjD%2FVlR6xbETgWK%2FrIYkXYmxXRm3NCr1zCOIYlxyhhOG1mglEhJ5t7eAaSctyXdsifBSJ44dn4g%2BHc9f1%2B%2BOOGju4F6%2FSBgcUJun5v9PHfDn0q4LnaGc1BKBw6VuDnyDJVBt3CLyL41uq%2B%2FRiT%2BW0%2F8APQPIVBHYCuDYA9nsLu2wFgv9AOlFDEU8IPHrHMFETPZGsZrgyVmLT0xGoghBVlLNU6JAQB1CMHNkKEfuBGPfnjGiGghQ%2BojF01RuC%2BGOGBOiMqc0BLklGlIIFiIEcLPitsTBTrj7RodjRTupSHczmsMVS5DKTpm6igqeuWFe%2FW6TAumFVHzEAJzaI%2FRHOSfsp2SZFkzLLzrCiytaIwFCYvMgM9XdgeG2exxRf6FlcIenOFniWUZYZ%2FS1Ypr3aEVSxp4nc2ijVAitbs1Tfz3VZ436HKMFBznL5ohTpZhaM96Ic0HeVRCNVHCoMdha%2Fci4cWby1c%2FjGKI6mmeZHrjoiv5cU%2FKdKpEm5hsahyD7S5nZrPEuv4%2BdVgFweGR8EvDl7rDd3rBe9UTuEp5x%2FUkaZOXWpiZQFIDgKUN1LlqAZIRwZJfDr10OVRUbmM8iZQvRXiaH%2BlKAbopVGMjlzUzXSXUcanYx0c5T3sebhR4yN8LmKc6hajGTcmSuj2JNsdaY%2BnO7C8B%2F1riFqNX8pU6%2FcWDaOT7vd%2BVDgwu9bj%2B7Fy4k5qZaz4zG6x%2BcxNe0loG2Flecum4hpDW6LXo18LLdA2N2mzGLIPlbQWp9Ful8T63tAtyfd%2Fi5T7UPnCKvRFRHXyqDZO9rL2mBSHbtcBElXeEYha1Y9V1G6fSJ7QDSC5kB01zy67y2NyQqZbRPmSFCc4AbLQvsfWza2Y0%2BalpCwnaVQk9%2FpXXJt9xQyfsoS%2BW3WN6xiBnvl1g7%2B56AWVz6rGQJ6Rg5bpjhyI70xtIAqJaK%2BobZnC7viCyxc3Flyhl49YYbnc0%2FPh7VvuMZ4M7%2B5gWjGlIscXjRt2pjwD3uhUeHsXBW%2FPNVAZXji8zXmQ07gs5IAG9X7IENiuuY%2BTYZNtyCmOHrS5eVarMUGQCiiMuki3L%2B9eLoQXrpEZeee6fR%2B1DNQVL6AxD2gmRk0fN%2BsHzfo9MelINgiVCwOghKhlsO8okbKvRKZj%2FXrDSCPqgW3ZZSxmfMnA1rAAtOVrsIESnQe1gS1fO%2FvU1w79Zhd17HhvD4VtPvJ87ybx2e7dLiuo9b2OTn3jMA768W3GLGGzpwJek3pPjsr25aATJrQc1q%2BPCeCimADM9M683DqVCcBMu9zvwgX510JHl%2BU36vfDBvy0bNASAJ9zKDTlgUAlx1mB9PnUkJFtOzWCi6KGb6SGrhlHnEwNk2S1iKQjboQmmVuSQ2AeFU%2Fu0HoW1Tq0znBkr451CMNG%2FWcT%2FNt48%2FUPOJldOffeKA9%2B%2BZyS6VVX%2FFaz0orrF37UoVOvei6Mz8g4Cs5Pac1ExLw174jONQdk%2FnClRV%2BuqysqrN5PPu7D4Pfl7b%2BLuZ%2F8ul2N%2F7p62l1Py70%2B%2BySnQbuzO5%2Fms%2FMZZDg57rssMnhmXGRi%2BFQyIPNr04lnWzv%2BaLX60RdXr35Z507%2FBw%3D%3D)

### [Диаграмма классов](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7VxtU9s4EP41zEBnYPwSO8lHCPSOO2hJQ6%2FlE6PYIvHhWMFWgPTD%2FfZbWfKbLDsm2O3djGfaEMkrWdY%2Bu3pWK%2BfAnKxefwvRenlNXOwfGJr7emCeHxjGyB7CJ6vY8gpLH%2FOKRei5vErPKmbeDywqNVG78VwcFQQpIT711sVKhwQBdmihDoUheSmKPRC%2FeNc1WuBSxcxBfrn2m%2BfSpXgsY5jV%2F469xTK5s26L51uhRFg8SbRELnnJVZkXB%2BYkJITyb6vXCfbZ3CXzwtt9rLiaDizEAW3S4GFy9aiHl8bfV%2BFfp98vns5v7z4fD8Ron5G%2FEU98jbzgmxewsfJx020yGdGLt%2FJRAKWzBxLQmbiiQxn53iKA7w6MBodQ8YxD6sE8nooLlKyh1ll6vnuFtmTDxhxR5DwmpbMlCb0f0C3yRZ9wOaQCEoZdkJixllCtQW2II5C5SSZCl6qu0WtB8ApFVFQ4xPfROvLm6WOsULjwgjNCKVkJofI8i6lnT4hfc1Vi3n%2FDZIVpuAURcdUWEBA2oA9F%2BSVDlDEQdcs8mhJBJFC8SLvOFA1fhK7foHdLK%2Bn9GIokuF9vouXZBp4%2FuHd8z3nE7uHRgXnKZAl0CXowTJ3NS1neaNBi48EHXP16yUTM0wxtHyTJr54sAZUfWPuC2LmHfLK4h%2F9ewATQBqa0KPKXh1%2B8YMGuPsPXEqxBizSGW0ge8YT4BPB7HhCOc8%2F3paoE6j5%2BoJVAj9bIgXtexTLng6zmi1AvqyLQ9sGPncLSc10cMJASiijiiGQPsCZeQGP1W2fwD%2FQ20U6sAwsGPoGynpXhHxMP6YQE8Cwwbew%2BGOD%2BghnkFUiu9wm78S0Azaa7CZ7Hg67grJfgXNKy78Xa41pOfLm%2Bl4pXoCwfZzq9ZSo%2FP9ZLejfLejcVOvbRHPs3JPKoR1j%2FIZeVdP%2FL1KsbDf3VqCv1Ggr1wvNqmW84nIJKF5gyIxdTwPwMiGrBxvfXNDzKeQXe%2Bp9c86PeK7QPm1Ez2AyMrnAzLOGmuFz0%2FKYVfjMYFwmOYSkcxlihecOsUb243Reg9ShYwCOk97NMiVDZ5fvpmup%2BdvF2yAdlBojiM7IJ3KgEuPRR34HBURXT%2BvzYjGFNUOBgv4Esoz4MQfhwOqMhZzwAdOYSDC2rWqMoqu4k8gm9Z%2BSPB1S1N4xlQ4zcbfy5SzLCgXtPCfwNAVu5Qa5wFEEgtaO560VNBiUzzLzFyxzzwoUllzNDDF%2Blq9NbZz0jMOnxqgLzDxZyH4mK3FrSLxx1C0fqhN9FJ1XeQ7c645PlsLjnk63pVx81XB70rsJfuxz%2BckqYdxZNKGXshPDrGnwzuI%2BJcXCqlWlmodOjuD4n0juS7oA2bgi0zhjosLz6X2%2FZshIvgQlgehraCg3V9UGBFtpaWf2mihZ2t882VC0kZwm34CAA98I4UK5CciCcL92Dnugm4i6H2ZAsNr1Ga6j0mZLj65MigYFrC25u2mwSk5modzn1Lic13%2FdwFyXkOqMuI9XS1lOXltSrYC5K9Xa1EzYqb3SySCW3phxOP8%2F%2FZpmwvVnLcbw1luvxSLrIg644KPuEXyY8JgN1FYIyVa%2B5htwBnTcL6XLt%2BJC%2BVEebvUtrHfPlbTw15lsgUZvH65fPD%2Ff0en68MY6%2Fz8%2Befvx5XN79TTM6PXNqhTmZ0gaeYv9uoCsj8BYcnVLnptLPJTnBXEavnBAEAztDEdsu%2FODO5S2d2ZN%2Fy%2BwvOajwYcW%2BJHtMk03IZvHGcw6nscRl4MIMMr4Ff2v2pzDdrOMGhw4zz4P8fhvIohXDVmz4n9AK8x05SfLKi0up9BJ8HA4rd%2Bpi%2F%2BqEGFH89bLSF%2FZusWwdtT7mPURPaSKjFoiecsSDnud1plxdb%2BgAu3J%2FVkXYKBxfa1tTSX99%2BrN9CJVpkxJCgxb2HpRDtksYStMdPW1qJ%2B85KtKmoSIPmR7%2BKuQhx10pvZzxVuXEBBDkdJhEnQoEooY9lQW9VXysknmg6WX8XRUOru59NiUBjnK7WmrBCNFNiPhaUSf5NhKn6sFZomCB40FfeXxwh%2FFuGp%2FTNzSfpWPe0UHvees8r93YKmvShyoj1M2uqFl507%2BnZm1pV3XWQ6nerqhZ1Y6%2B8KmtUbOkv1LCkF1NHWcS%2BXEPI0JKOX%2BQOaIm0phepb1zwfRudd4vbV3ye9n9d7dPbzWJHam7xwjSuxW7qB1F74JbNlLF0T%2BlD05cY%2BtmmlBtOfPKN557CtzWqw3DIgW2VGeFhyrN211RYF2dI6nKovamX2f6qRm9i36pACCfxWxP%2F%2BV8QU%2B%2FWlNvchZ%2Fl3q7ol96OTPA1%2F2UT709HVrmV1L%2BUyFRn%2F1USVekPCvl%2Bd1nOKhOdRZFy1nR3re1C35V7KFc3LSuFjejwbY%2FIOaUvfoKJbKO5xpqPnp%2BQj6gJKgHuEqgHnSVXnn16Hemj5OhJYp3Qj3s%2B%2FlrvrBNCgE8GG9lJcW7%2FLWsWVxK2lWyj4hsQkc8S%2B27KECiWKS1c9cWu4WXfMvqzb83kOg4xD5EC8%2B4MLSa9xRuCI8zBJDSHKr8TkTSBX9K0SpDRamjdNO4qiM%2BC6WOAAJomxMT9lU94IF0H612WNbYqhGHL%2Fz%2B%2B75LoVanKi3SOvj1PPJPrGbYP9ZOtLjDDP4nxtDYYQJx6QaHHswMCy3eaRfJ2py3i9qXUv7fhpE8bko8zU4Mw5QGbIqfMGhqsJL8u01jvJivN9fT8fc%2FX9Zfr83V3fYJKc7IZJv5fajbzvFiTdOLijUVdED5Hn8b6R6l2tXHZJjjS9QfE8I5Ib6UqIBppCTEu8Qcn0RFIcXxF34MJc4MqfuJd9lY9oj1NGegFPtuGjuh07NU2sCyW38bv42TKcoR9ydTulOu6mRKV%2B%2FiK0dcdTIl9RHVAbcmZz7kUHbuPm1wuM29GUrxas1aTSNRI7UQofQtKbgodajMXU78%2BU9evH8d62dBt%2BHvAQxbyAkoh1w%2BEVMXPsx9wtgJJzByZTGoiEVy5XxUsWd0rI5GhuagPh6Bwl7xRN0h3Hw4UQeFXxFNWJoUTYz2jCZse0dHLUUTum4UWaRujloNDz7NgsXp789P2%2BH8D%2FTlbrq9GFnHDX4fJ4d8x0dR5Dky9rNqJb6Lwe8YrL3N4LeTmNZSeB%2BrpTBXwpMtbwk2DnOljgZmR%2Fs%2F8n30Yfe4fJtH3g%2BXAMWBhM2RvQ82s93RgW3m3LJ%2Bommjbtxy7UtgO%2F2y9d%2ByCGmDcSQDualFjKWtx1FXO6LSxo%2BuDev3RPX0xx4rWnRjROUzn60ZUUJCAOGDIuIt%2B82Iz1MhW7LI8aDV1WIntRn%2BL01oJJnQcF8TGkkvfNmdsR2zaKtj42ewHVWOuNoi3ponyGBs7EXpNbAmo0Drs%2FLPoPW6gtfXnfv6JbxeOlpvy1uoTZE%2BHOzoqCWkW4Mi0JMH6BboPyUb%2FJaE2P6s5lfmpNLfc065775%2BVT4Op0v7cC2hTb6PaZnvQRsUsx%2Bi5uLZr3mbF%2F8C)

### [Docker g++](https://hub.docker.com/repository/docker/photolife/first_docker)

### [Блок схемы алгоритмов](https://github.com/igorshurub/PhotoLife/blob/master/%D0%B1%D0%BB%D0%BE%D0%BA-%D1%81%D1%85%D0%B5%D0%BC%D1%8B%20%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%D0%BE%D0%B2.docx)

### [ТЗ](https://github.com/igorshurub/PhotoLife/blob/master/%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5%20%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5.docx)

### [Рук-во пользователя](https://github.com/igorshurub/PhotoLife/blob/master/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE%20%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F.docx)

### [Сервер Docker](https://hub.docker.com/repository/docker/photolife/server_photolife)

### [Документация разработчика](https://drive.google.com/drive/folders/1roPdh-ytH58z4yB4UPjt9UCND6qnQovR)
