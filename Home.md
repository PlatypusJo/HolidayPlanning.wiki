Секретный код нужно закинуть в HolidayPlanningApi. Пришить к сборке невозможно из-за требований безопасности. 

[holidayplanning-da398-firebase-adminsdk-fbsvc-5c8115c79c.json](https://github.com/user-attachments/files/19095271/holidayplanning-da398-firebase-adminsdk-fbsvc-5c8115c79c.json)


БД:
https://console.firebase.google.com/u/0/project/holidayplanning-da398/firestore/databases/-default-

Как и куда добавлять ключ google?

Скачать ключ .json в папку HolidayPlanningApi.
Прописать в Program.cs в string path на рисунке в @""
![изображение](https://github.com/user-attachments/assets/cab0d7f7-ce8b-4014-a212-f54b7b79ff01)

Клиент: https://github.com/Sharik2468/HolidayPlanningClient
Если проблемы при обновлении можно склонировать при помощи git clone https://github.com/PlatypusJo/HolidayPlanning --recurse-submodules
