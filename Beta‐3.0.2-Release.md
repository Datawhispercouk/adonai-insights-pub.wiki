# Beta‐3.0.2 Release

This Release has the fixes for List Session APIs. A tiny fix for your Awesome Project! 

## Fixes

### List Sessions APIs   - `/sessionservice/sessions`  

1. Removed `PartitionKey`, `RowKey` and `chat_history` keys from the response
2. Added a new query parameter `not_empty` which if `True` returns only those sessions whose title is `''` it will be true by default. If you want to list all sessions then you can use `not_empty=False`  
3. Fixed inconsistent pagination 


Sample Response for `not_empty=False`: 

```json
{
    "status": "200",
    "message": "Sessions retrieved successfully",
    "page": 2,
    "size": 10,
    "total_results": 17,
    "total_pages": 2,
    "results": [
        {
            "Timestamp": "2024-10-07T14:30:43.874853+00:00",
            "session_id": "6578-2857-6209",
            "title": "",
            "start_time": "20_00_42-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A30%3A43.8748539Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:30:34.650420+00:00",
            "session_id": "8972-4716-8169",
            "title": "",
            "start_time": "20_00_33-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A30%3A34.6504205Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:29:59.323783+00:00",
            "session_id": "1410-9872-2122",
            "title": "",
            "start_time": "19_59_58-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A29%3A59.3237835Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:29:24.014073+00:00",
            "session_id": "5828-2281-9470",
            "title": "",
            "start_time": "19_59_22-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A29%3A24.0140739Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:19:31.341677+00:00",
            "session_id": "7147-0584-6457",
            "title": "",
            "start_time": "19_49_30-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A19%3A31.3416779Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:19:12.069499+00:00",
            "session_id": "9548-7528-5084",
            "title": "Some title",
            "start_time": "19_48_54-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A19%3A12.0694994Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:16:26.200326+00:00",
            "session_id": "8051-8255-1698",
            "title": "",
            "start_time": "19_46_25-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A16%3A26.2003266Z'\""
        }
    ]
}

```

Sample Response for `not_empty=True`: 
```json
{
    "status": "200",
    "message": "Sessions retrieved successfully",
    "page": 1,
    "size": 10,
    "total_results": 4,
    "total_pages": 1,
    "results": [
        {
            "Timestamp": "2024-10-07T20:23:26.552579+00:00",
            "session_id": "2229-7768-4681",
            "title": "some title 3",
            "start_time": "20_01_44-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T20%3A23%3A26.5525793Z'\""
        },
        {
            "Timestamp": "2024-10-07T20:23:14.533394+00:00",
            "session_id": "4002-2712-5152",
            "title": "some title 2",
            "start_time": "20_02_37-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T20%3A23%3A14.5333946Z'\""
        },
        {
            "Timestamp": "2024-10-07T20:23:06.564413+00:00",
            "session_id": "4886-8047-7536",
            "title": "some title 1",
            "start_time": "20_02_04-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T20%3A23%3A06.5644133Z'\""
        },
        {
            "Timestamp": "2024-10-07T14:19:12.069499+00:00",
            "session_id": "9548-7528-5084",
            "title": "Some title",
            "start_time": "19_48_54-07th-October-2024",
            "vds_id": "6593-9035-3102",
            "etag": "W/\"datetime'2024-10-07T14%3A19%3A12.0694994Z'\""
        }
    ]
}

```