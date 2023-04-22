## `GET /api/note/column/{id}`

Описание: Получение списка заметок указанной колонки

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "notes": [
        {
            "note": {
                "id": 19,
                "text": "Привет, мир!",
                "createTime": "2023-04-22T09:58:04.917194Z",
                "updateTime": null,
                "column": null
            },
            "files": []
        },
        {
            "note": {
                "id": 20,
                "text": "Привет, мир!2",
                "createTime": "2023-04-22T10:02:06.667195Z",
                "updateTime": null,
                "column": null
            },
            "files": [
                {
                    "id": 275,
                    "fileName": "53976301-4fce-44ee-9831-ae0899ec554c.jpg",
                    "oldFileName": "п.jpg"
                },
                {
                    "id": 276,
                    "fileName": "fa4fc4f6-ab50-4f05-a3c6-4268fb50af18.pdf",
                    "oldFileName": "Результаты.pdf"
                },
                {
                    "id": 277,
                    "fileName": "bdaa5df7-0fe9-4362-8e35-10ddfecdc6ee.png",
                    "oldFileName": "Рисунок1.png"
                }
            ]
        }
    ]
  }
  ```

* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина. 
  Тело:  
  ```json
  {
    
  }
  ```

* Статус: 404  
  Причина: Нет такой записи или попытка получить данные другого пользователя.
  Тело:  
  ```json
  {
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
    "title": "Not Found",
    "status": 404,
    "traceId": "00-46f817bd9bd46aadf34235280c38a6be-4e9c9f091d094cd7-00"
  }
  ```
---

## `GET /api/note/{id}`

Описание: Получение заметки по id.

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "note": {
        "note": {
            "id": 20,
            "text": "Привет, мир!2",
            "createTime": "2023-04-22T10:02:06.667195Z",
            "updateTime": null,
            "column": null
        },
        "files": [
            {
                "id": 275,
                "fileName": "53976301-4fce-44ee-9831-ae0899ec554c.jpg",
                "oldFileName": "п.jpg"
            },
            {
                "id": 276,
                "fileName": "fa4fc4f6-ab50-4f05-a3c6-4268fb50af18.pdf",
                "oldFileName": "Результаты.pdf"
            },
            {
                "id": 277,
                "fileName": "bdaa5df7-0fe9-4362-8e35-10ddfecdc6ee.png",
                "oldFileName": "Рисунок1.png"
            }
        ]
    }
  }
  ```

* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина. 
  Тело:  
  ```json
  {
    
  }
  ```

* Статус: 404  
  Причина: Нет такой записи или попытка получить данные другого пользователя.
  Тело:  
  ```json
  {
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
    "title": "Not Found",
    "status": 404,
    "traceId": "00-46f817bd9bd46aadf34235280c38a6be-4e9c9f091d094cd7-00"
  }
  ```

---

## `POST /api/note`

Описание: Создание нового листа

Параметры:
* token : String : Токен
* columnid: Long : id колонки
* text : String : Текст заметки
* files: File[] : Список файлов (Не обязателен)

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "note": {
        "id": 19,
        "text": "Привет, мир!",
        "createTime": "2023-04-22T09:58:04.9171941Z",
        "updateTime": null,
        "column": {
            "id": 17,
            "title": "TestColumn5",
            "list": null
        }
    }
  }
  ```
* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина. 
  Тело:  
  ```json
  {
    
  }
  ```
* Статус: 500  
  Причина: Не удалось создать запись в базе данных.  
  Тело:  
  ```json
  {
    
  }
  ```
---