# API Documentation

## Overview

This API provides endpoints to interact with listings in a gaming context, allowing users to retrieve a list of available listings and details about specific listings. The API is built using Rust and utilizes the Warp framework for handling HTTP requests.

## Base URL

```
http://<my-server>/api
```

## Endpoints

### 1. Get Listings

- **Endpoint:** `/listings`
- **Method:** `GET`
- **Query Parameters:**
  - `page` (optional): The page number to retrieve (default is 1).
  - `per_page` (optional): The number of listings per page (default is 20, maximum is 100).
  - `category` (optional): Filter listings by [category](https://github.com/LittleNightmare/remote-party-finder/blob/main/server/src/ffxiv/duties.rs#L14). 
  - `world` (optional): Filter listings by world. e.g `水晶塔`, `紫水栈桥`, `潮风亭`, `拉诺西亚`...
  - `search` (optional): Search for listings by name or description.
  - `datacenter` (optional): Filter listings by datacenter. e.g. `豆豆柴`, `猫小胖`, `莫古力`, `陆行鸟`

- **Response:**
  - **Status Code:** `200 OK`
  - **Content:**
```json
{
   "data":[
      {
         "id": 1234567890,
         "name":"玩家名字",
         "description":"",
         "created_world":"潮风亭",
         "home_world":"潮风亭",
         "category":"None",
         "duty":"无",
         "min_item_level":0,
         "slots_filled":1,
         "slots_available":8,
         "time_left":17.86,
         "updated_at":"2025-03-02T16:51:07.599+00:00",
         "is_cross_world":true,
         "datacenter":"莫古力"
      }
   ],
   "pagination":{
      "total":1786,
      "page":1,
      "per_page":20,
      "total_pages":90
   }
}
```

### 2. Get Listing Details

可能有问题，我一直失败
- **Endpoint:** `/listing/{id}`
- **Method:** `GET`
- **Path Parameters:**
  - `id`: The ID of the listing to retrieve.

- **Response:**
  - **Status Code:** `200 OK`
  - **Content:**
    ```json
    {
      "id": 1,
      "name": "Example Listing",
      "description": "This is an example listing.",
      "created_world": "World A",
      "home_world": "World B",
      "category": "Category 1",
      "duty": "Duty Example",
      "min_item_level": 10,
      "slots_filled": 2,
      "slots_available": 3,
      "time_left": 120.0,
      "updated_at": "2023-10-01T12:00:00Z",
      "is_cross_world": false,
      "beginners_welcome": true,
      "duty_type": "Raid",
      "objective": "Complete the dungeon",
      "conditions": "Level 10+",
      "loot_rules": "Need before greed",
      "slots": [
        {
          "filled": true,
          "role": "Tank",
          "job": "Paladin"
        },
        {
          "filled": false,
          "role": "DPS",
          "job": "Warrior"
        }
      ],
      "datacenter": "DataCenter 1"
    }
    ```

- **Error Responses:**
  - **Status Code:** `404 Not Found`
    - **Content:**
      ```json
      {
        "error": "未找到招募信息"
      }
      ```
  - **Status Code:** `500 Internal Server Error`
    - **Content:**
      ```json
      {
        "error": "数据库查询错误"
      }
      ```

## Notes

- The API uses MongoDB for data storage and retrieval.
- The `time_left` field represents the remaining time for the listing in seconds.
- The `pagination` object provides information about the total number of listings, the current page, the number of listings per page, and the total number of pages available.

This documentation provides a comprehensive overview of the API's functionality, allowing developers to integrate and utilize the endpoints effectively.
