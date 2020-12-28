[[images/Screen Shot 2020-12-28 at 2.34.34 PM.png]]

# Users

| column name      | data type      | details               |
| ---------------- | -------------- | --------------------- |
| `id`             | integer serial | not null, primary key |
| `firstName`      | string         | not null              |
| `email`          | string         | not null, unique      |
| `hashedPassword` | bytea          | not null              |
| `createdAt`      | datetime       | not null              |
| `updatedAt`      | datetime       | not null              |

- `Users` hasMany `Orders`
- `Users` hasOne `Shops`

# Orders

| column name   | data type      | details               |
| ------------- | -------------- | --------------------- |
| `id`          | integer serial | not null, primary key |
| `totalAmount` | float          |
| `createdAt`   | datetime       | not null              |
| `updatedAt`   | datetime       | not null              |
| `userId`      | integer        | not null, foreign key |

- `userId` references `Users`
- `Orders` hasMany `OrderDetails`
- `Orders` belongsTo `Users`

# Shops

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| `id`        | integer   | not null, primary key |
| `shopName`  | string    | not null, unique      |
| `userId`    | integer   | not null, foreign key |
| `createdAt` | datetime  | not null              |
| `updatedAt` | datetime  | not null              |

- `Shops` belongsTo `Users`
- `Shops` hasMany `ArtProducts`

# ArtProducts

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| `id`              | integer   | not null, primary key |
| `title`           | string    | not null              |
| `description`     | string    | not null              |
| `price`           | float     | not null              |
| `numberAvailable` | integer   |
| `images`          | blob      | not null              |
| `categories`      | varchar   |
| `shopId`          | integer   | not null, foreign key |
| `createdAt`       | datetime  | not null              |
| `updatedAt`       | datetime  | not null              |

- `shopId` references `Shops`
- `ArtProducts` belongsTo `Shops`
- `ArtProducts` hasMany `OrderDetails`

# OrderDetails

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| `id`              | integer   | not null, primary key |
| `orderId`         | integer   | not null, foreign key |
| `artProductId`    | integer   | not null, foreign key |
| `artProductTitle` | string    | not null              |
| `artProductPrice` | float     | not null              |
| `quantity`        | int       | not null              |
| `createdAt`       | datetime  | not null              |
| `updatedAt`       | datetime  | not null              |

- `orderId` references `Orders`
- `artProductId` references `ArtProducts`
- `OrderDetails` belongsTo `Orders`
- `OrderDetails` belongsTo `ArtProducts`
