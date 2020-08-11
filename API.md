The API can be accessed through `/api`.

## `/photos`
### **`GET`**
**Description:** Get a list of all photo UUIDs  
**Response:**
``` json
[
"uuid1",
"uuid2"
]
```
### **`POST`**
**Description:** Upload new photo(s)

## `/photos/:uuid`
### **`GET`**
**Description:** Get image file for `uuid`  
**Response:** Image
### **`DELETE`**
**Description:** Delete image with `uuid`
### **`POST`**
**NOTE:** *feature not complete*  
**Description:** Modify photo details 


