## `GET /api/list`

Описание: Получение списка листов авторизованного пользователя

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "lists": [
        {
            "id": 14,
            "title": "Grep",
            "file": {
                "id": 80,
                "fileName": "90e25f1a-0bde-4d58-ba67-dbb53a2752de.docx",
                "oldFileName": "Ответы.docx"
            },
            "user": null
        },
        {
            "id": 15,
            "title": "Grep",
            "file": {
                "id": 81,
                "fileName": "04ca150a-2a7d-4371-9108-b6c053032284.docx",
                "oldFileName": "Ответы.docx"
            },
            "user": null
        }]
  }
  ```

* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина 
  Тело:  
  ```json
  {
    
  }
  ```

* Статус: 404  
  Причина: Нет такой записи или попытка получить данные другого пользователя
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
## `GET /api/list/{id}`

Описание: Получение листа по id

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "list": {
        "id": 16,
        "title": "Grep",
        "file": {
            "id": 82,
            "fileName": "1024ea6d-9bd2-4155-94a4-93e409d51e6b.docx",
            "oldFileName": "Ответы.docx"
        },
        "user": null
    }
  }
  ```

* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина 
  Тело:  
  ```json
  {
    
  }
  ```

* Статус: 404  
  Причина: Нет такой записи или попытка получить данные другого пользователя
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
## `POST /api/list`

Описание: Создание нового листа

Параметры:
* token : String : Токен
* title : String : Название
* image : File : Файл с расширением jpg, png, gif, jpeg, bmp, svg (Не обязателен)

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "list": {
        "id": 29,
        "title": "\"Лист1\"",
        "file": {
            "id": 256,
            "fileName": "17fb3bc2-245b-4693-8324-a11c6af9c3db.png",
            "oldFileName": "output-onlinepngtools.png"
        },
        "user": {
            "id": 39,
            "email": "a@a",
            "password": "123456",
            "file": null
        }
    }
  }
  ```
* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина 
  Тело:  
  ```json
  {
    
  }
  ```
* Статус: 500  
  Причина: Не удалось создать запись в базе данных  
  Тело:  
  ```json
  {
    
  }
  ```
---
## `PUT /api/list`

Описание: Изменение листа

Параметры:
* token : String : Токен
* id : Long : id листа
* title : String : Название (Не обязателен)
* image : File : Файл с расширением jpg, png, gif, jpeg, bmp, svg (Не обязателен)

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "list": {
        "id": 29,
        "title": "\"Лист2\"",
        "file": {
            "id": 257,
            "fileName": "c6bf0d96-ccfe-4ba0-9235-441c2892fa1b.png",
            "oldFileName": "output-onlinepngtools (1).png"
        },
        "user": null
    }
  }
  ```
* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина 
  Тело:  
  ```json
  {
    
  }
  ```
* Статус: 500  
  Причина: Не удалось записать изменения  
  Тело:  
  ```json
  {
    
  }
  ```
---
## `DELETE /api/list/{id}`

Описание: Удаление листа

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Причина: Имя пользователя уникально  
  Тело:
  ```json
  {
    "list": {
        "id": 29,
        "title": "\"Лист2\"",
        "file": null,
        "user": null
    }
  }
  ```
* Статус: 401  
  Причина: Пользователь не авторизован или истёк срок токина 
  Тело:  
  ```json
  {
    
  }
  ```
* Статус: 500  
  Причина: Не удалось удалить запись 
  Тело:  
  ```json
  {
    
  }
  ```