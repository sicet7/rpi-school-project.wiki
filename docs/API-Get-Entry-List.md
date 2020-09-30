`GET /api/entry`<br/>
If you want a list of entries you can send a HTTP `GET` request to 
`/api/entry` and get a list of entries between `1` and `500` in length.

### Query Parameters (Optional)
Name: `skip`<br/> 
Default: `0`<br/>
Max Value: No Max

Name: `take`<br/>
Default: `20`<br/>
Max Value: `500`

Name: `orderby`<br/>
Default: None.<br/>
Possible Values: `id`, `sound`, `temp`, `light`, `humidity`, `celsius`, `fahrenheit`, `kelvin`, `created_at`, `updated_at`

Name: `direction`<br/>
Default: `asc`<br/>
Possible Values: `asc`, `desc`

Name: `token`<br/>
Default: None<br/>
Valid Value: a UUID V4

### Headers
None.

### Content / DTO
None.

### Response
```json
{
    "skip": 0,
    "take": 20,
    "total": 243,
    "data": [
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
        },
        {
            "id": "27163f07-32e4-46eb-9d71-e8528f935b33",
            "sound": "0",
            "temp": "0.7831500000",
            "light": "1.0000000000",
            "humidity": "42.0000000000",
            "celsius": "25.0000000000",
            "fahrenheit": "77.0000000000",
            "kelvin": "298.1500000000",
            "token": "f2a3fbfb-912a-42ec-8c1c-7c6aec99a678",
            "created_at": "2020-09-24T13:53:52+0000",
            "updated_at": "2020-09-24T13:53:52+0000"
        },
        ...
    ]
}
```