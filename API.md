## **City**

<div>

</div>
<div>

### **A city has the following attributes:**
```
city
X
Y
radius
```

---

### **All cities**

**GET** `/v1/cities`

`Result:`

```json
[
    {
        "id": 1,
        "city": "Stockholm",
        "X": "59.3251172",
        "Y": "18.0710935",
        "radius": "0.16363636363636",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 2,
        "city": "Malmö",
        "X": "55.6052931",
        "Y": "13.0001566",
        "radius": "0.11818181818182",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 3,
        "city": "Göteborg",
        "X": "57.7072326",
        "Y": "11.9670171",
        "radius": "0.1",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    }
]
```

**PUT** `/v1/cities`

### **A specific city**

**GET** `/v1/cities/{id}`

**PUT** `/v1/cities/{id}`

**DELETE** `/v1/cities/{id}`

## **Subscriptions**

<div>

</div>
<div>

### **A subscription has the following attributes:**
```
id
start_date
renewal_date
paid
customer_id
```
### **All subscriptions**

**GET** `/v1/subscriptions`

**POST** `/v1/subscriptions`

**PUT** `/v1/subscriptions`

### **One subscription**

**GET**` /v1/subscriptions/{id}`

**PUT**` /v1/subscriptions/{id}`

## **Bike History**

### **A bike history has the following attributes:**
```
start_x
start_y
start_time
stop_x
stop_y
stop_time
customer_id
bike_id
```

**GET** `/bikehistory/user/{id}`

**GET** `bikehistory/user/{customer_id}`

---

## **Parkingspace**

<div>

</div>
<div>

### **A parkingspace has the following attributes:**
```
X
Y
radius
name
```
### **All parkingspaces**

**GET** `/v1/parkingspaces`

**POST** `/v1/parkingspaces`

**PUT** `/v1/parkingspaces`

### **One parkingspace**

**GET**` /v1/parkingspaces/{id}`


**`GET /v1/parkingspaces/2`**


**Result:**
```json
{
    "id": 2,
    "X": "55.5802931",
    "Y": "13.0001566",
    "radius": "0.0090909090909091",
    "available": null,
    "name": "Red hawk",
    "created_at": "2021-12-13T14:23:57.000000Z",
    "updated_at": "2021-12-13T14:23:57.000000Z"
}
```

**POST** `/v1/parkingspaces/{id}`

**PUT** `/v1/parkingspaces/{id}`

---

## **Order**

</div>
<div>

</div>
<div>

### **An order has the following attributes:**
```
customer_id
order_date
total_price
```
---

### **All orders**

**GET** `/v1/orders`

**POST** `/v1/orders`

### **One order**

**<span dir="">GET</span>**<span dir=""> </span>`/v1/order/{order_id}`

---

## **Chargingstation**

</div>
<div>

</div>
<div>

### **A charging station has the following attributes:**
```
X
Y
status
radius
name
```
**POST** `v1/chargingstation`

### **Get bikes that are at the charging station**

**GET** `/v1/chargingstation/{id}`

---

## **User**

<div>

</div>
</div>
<div>

### **An user has the following attributes:**
```
id
email
balance
card_info
csv
expiration_date
```
---

### **All Users**

**GET** `/v1/users/`

### **One user**

**GET** `/v1/users/{user_id}`

**POST** `/v1/users/{user_id}`

**PUT** `/v1/users/{user_id}`

**DELETE** `/v1/user/{user_id}`

---

## **Bikes**

<div>

</div>
</div>
<div>

### **A bike has the following attributes:**
```
battery
velocity
X
Y
name
status
```
### **Get all bikes**

**GET** `/v1/bikes`

**GET /v1/bikes**
```json
[
    {
        "id": 1,
        "name": "Spark-Kiara",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "63.0",
        "Y": "15.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 2,
        "name": "Spark-Osborne",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "66.0",
        "Y": "15.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 3,
        "name": "Spark-Katrina",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "59.0",
        "Y": "17.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 4,
        "name": "Spark-Jovany",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "62.0",
        "Y": "13.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 5,
        "name": "Spark-Kira",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "65.0",
        "Y": "14.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 6,
        "name": "Spark-Thalia",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "62.0",
        "Y": "16.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 7,
        "name": "Spark-Merritt",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "61.0",
        "Y": "14.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 8,
        "name": "Spark-Loyce",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "56.0",
        "Y": "12.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 9,
        "name": "Spark-Kailey",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "63.0",
        "Y": "16.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 10,
        "name": "Spark-Cathrine",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "56.0",
        "Y": "14.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 11,
        "name": "Spark-Walton",
        "status": "available",
        "battery": "29",
        "velocity": "0",
        "X": "58.0",
        "Y": "17.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 12,
        "name": "Spark-Scotty",
        "status": "unavailable",
        "battery": "29",
        "velocity": "0",
        "X": "56.0",
        "Y": "17.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 13,
        "name": "Spark-Thelma",
        "status": "service",
        "battery": "100",
        "velocity": "0",
        "X": "56.0",
        "Y": "15.0",
        "created_at": "2021-12-13T14:23:56.000000Z",
        "updated_at": "2021-12-13T14:23:56.000000Z"
    },
    {
        "id": 14,
        "name": "Sparky-rttuio",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "59.3251172",
        "Y": "18.0710935",
        "created_at": "2021-12-13T14:24:02.000000Z",
        "updated_at": "2021-12-13T14:24:02.000000Z"
    },
    {
        "id": 15,
        "name": "Sparky-Klas",
        "status": "available",
        "battery": "100",
        "velocity": "0",
        "X": "59.3251172",
        "Y": "18.0710935",
        "created_at": "2021-12-13T14:24:16.000000Z",
        "updated_at": "2021-12-13T14:24:16.000000Z"
    }
```
]


### **A specific bike**

**GET** `/v1/bike/{bike_id}`

**PUT** `/v1/bike/{bike_id}`

**DELETE** `/v1/bike/{bike_id}`

</div>
</div>