# API Documentation

For more info check out [our Postman collection](https://github.com/Artyom-Kitov/ezhednevnik/blob/master/EZHEDNEVNIK.postman_collection.json). Available only in Russian.

## Endpoints

### GET /tasks
- Description: get all tasks
- Response:
```json
[
    {
        "id": "goga-228-1337",
        "name": "Зафигачить ЕЖЕДНЕВНИК",
        "description": "Чё тут непонятного? Надо срочно сделать ЕЖЕДНЕВНИК!!!!!! Иначе нас всех ОТЧИСЛЯТ НАХРЕН!!!!!(!)11",
        "priority": "critical",
        "status": "in progress",
        "createdAt": "2024-04-01T21:00:00.817Z",
        "deadline": "2024-04-07"
    },
    {
        "id": "123abc",
        "name": "Сделать фронт",
        "description": "Тоха, сделай красивый фронт с трясущимся фоном",
        "priority": "high",
        "status": "to do",
        "createdAt": "2024-04-01T21:00:00.817Z",
        "deadline": "2024-04-07"
    },
    {
        "id": "129837sldjaf",
        "name": "Сделать Бэк",
        "description": "Мих, сделай бэк пж",
        "priority": "medium",
        "status": "done",
        "createdAt": "2024-04-01T21:00:00.817Z",
        "deadline": "2024-04-07"
    },
    {
        "id": "idididid",
        "name": "Тесты",
        "description": "Сделайте грёбаные тесты",
        "priority": "low",
        "status": "in progress",
        "createdAt": "2024-04-01T21:00:00.817Z",
        "deadline": "2024-04-07"
    }
]
```

### POST /tasks
- Description: create a new task
- Request body:
```json
{
    "name": "Сделать ежедневник",
    "description": "Сделать ежедневник, чё не понятного-то???",
    "priority": "critical",
    "status": "to do",
    "deadline": "2024-04-07"
}
```
- Response:
```json
{
    "id": "228-1337",
    "name": "Сделать ежедневник",
    "description": "Сделать ежедневник, чё не понятного-то???",
    "priority": "critical",
    "status": "to do",
    "deadline": "2024-04-07"
}
```

### PUT /tasks/{uuid}
- Description: edit task by UUID
- Parameters: uuid - UUID of the task
- Request body:
```json
{
    "name": "Не делать ежедневник",
    "description": "Отбой, ежедневник не делаем, отчисляемся дружно всей командой.",
    "priority": "low",
    "status": "done",
    "deadline": null
}
```
- Response:
```json
{
    "id": "228-1337",
    "name": "Не делать ежедневник",
    "description": "Отбой, ежедневник не делаем, отчисляемся дружно всей командой.",
    "priority": "low",
    "status": "done",
    "deadline": null
}
```

## DELETE /tasks/{uuid}
- Description: delete task by UUID
- Parameters: uuid - UUID of the task
- Response: 200 OK