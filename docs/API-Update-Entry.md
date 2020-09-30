`PUT /api/entry/{id}`<br/>
`PATCH /api/entry/{id}`<br/>
There is two ways to update entries with the API,<br/>
The `{id}` part must be replaced with a UUID V4 matching the id of an existing entry.

### Headers
`Content-Type: application/json`<br/>
`Authorization: bearer <my-token>`

### Content / DTO
#### `PATCH`
```typescript
interface EntryPatchDTO {
    sound?: string;// optional numeric string
    temp?: string;// optional numeric string
    light?: string;// optional numeric string
    humidity?: string;// optional numeric string
    celsius?: string;// optional numeric string
    fahrenheit?: string;// optional numeric string
    kelvin?: string;// optional numeric string
}
```
##### Example:
```json
{
    "sound": "24565",
    "temp": "0.850794",
    "light": "0.841758"
}
```

#### `PUT`
```typescript
interface EntryPutDTO {
    sound: string;// numeric string
    temp: string;// numeric string
    light: string;// numeric string
    humidity: string;// numeric string
    celsius: string;// numeric string
    fahrenheit: string;// numeric string
    kelvin: string;// numeric string
}
```
##### Example:
```json
{
    "sound": "24565",
    "temp": "0.850794",
    "light": "0.841758",
    "humidity": "55",
    "celsius": "24",
    "fahrenheit": "80.6",
    "kelvin": "300.15"
}
```

### Response
```json
{
    "id": "b29cfe0c-5d9a-49b8-9fcc-f94c1f862082",
    "sound": "0",
    "temp": "0.7831500000",
    "light": "1.0000000000",
    "humidity": "43.0000000000",
    "celsius": "25.0000000000",
    "fahrenheit": "77.0000000000",
    "kelvin": "298.1500000000",
    "token": "f2a3fbfb-912a-42ec-8c1c-7c6aec99a678",
    "created_at": "2020-09-24T13:53:58+0000",
    "updated_at": "2020-09-24T13:53:58+0000"
}
```