Nodture uses MySQL to store information about photos and users.

Database versions: [`pre-0.1.2`](#pre-012) [`0.1.2`](#012)

## pre-0.1.2
### Tables
- photos

### photos
| Column | Data |
|-|-|
| id | INT AUTO_INCREMENT PRIMARY KEY |
| uuid | TEXT NOT NULL |
| type | TEXT NOT NULL |

## 0.1.2
### Tables
- photos
- users

### photos
| Column | Data |
|-|-|
| photo_id | INT AUTO_INCREMENT PRIMARY KEY |
| user_uuid | TEXT NOT NULL |
| photo_uuid | TEXT NOT NULL |
| photo_type | TEXT NOT NULL |

### users
| Column | Data |
|-|-|
| user_id | INT AUTO_INCREMENT PRIMARY KEY |
| user_uuid | TEXT NOT NULL |
| user_name | TEXT NOT NULL |
| user_password | TEXT NOT NULL |