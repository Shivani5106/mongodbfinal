# Exp 8 CRUD Operations on Products Collection using MongoDB


## AIM:

To implement **CRUD (Create, Read, Update, and Delete) Operations using MongoDB** on a Products collection to store, retrieve, modify, and delete product information.

## DESIGN STEPS:

### Step 1:

Fork the given repository and clone the forked repository from GitHub.

### Step 2:

Open **MongoDB Shell (mongosh)** or MongoDB Compass and create a database for storing product information.

### Step 3:

Create a collection named **Products** with the fields **id, name, brand, price, category, stock,** and **tags**.

### Step 4:

Insert the following product records into the Products collection.

| id | name       | brand    | price | category    | stock | tags                       |
| -- | ---------- | -------- | ----: | ----------- | ----: | -------------------------- |
| 1  | Laptop     | Dell     | 55000 | Electronics |    30 | ["computer", "technology"] |
| 2  | Smartphone | Samsung  | 30000 | Electronics |    50 | ["mobile", "android"]      |
| 3  | Headphones | Sony     |  2500 | Accessories |   100 | ["audio", "music"]         |
| 4  | Smartwatch | Apple    | 45000 | Electronics |    20 | ["wearable", "ios"]        |
| 5  | Keyboard   | Logitech |  1200 | Accessories |    80 | ["computer", "typing"]     |

### Step 5:

Perform the **Create operation** by inserting all the given product documents into the Products collection.

### Step 6:

Perform the **Read operation** to display all the documents available in the Products collection.

### Step 7:

Retrieve products based on conditions such as **product ID, category, price, brand, stock,** and **tags**.

### Step 8:

Perform the **Update operation** to modify selected product information such as **price, stock,** or **tags**.

### Step 9:

Perform an update operation on multiple documents belonging to a particular product category.

### Step 10:

Perform the **Delete operation** to remove a selected product document from the Products collection.

### Step 11:

Display the final Products collection and verify the changes made through the CRUD operations.

### Step 12:

Execute all the MongoDB commands, capture the required outputs, commit the completed experiment, and push the changes to the forked GitHub repository.

## PROGRAM:

## Select Database

```javascript
use mydb
```

## INSERT - Insert Multiple Products

```javascript
db.products.insertMany([
    {
        _id: 1,
        name: "Laptop",
        brand: "Dell",
        price: 55000,
        category: "Electronics",
        stock: 30,
        tags: ["computer", "technology"]
    },
    {
        _id: 2,
        name: "Smartphone",
        brand: "Samsung",
        price: 30000,
        category: "Electronics",
        stock: 50,
        tags: ["mobile", "android"]
    },
    {
        _id: 3,
        name: "Headphones",
        brand: "Sony",
        price: 2500,
        category: "Accessories",
        stock: 100,
        tags: ["audio", "music"]
    },
    {
        _id: 4,
        name: "Smartwatch",
        brand: "Apple",
        price: 45000,
        category: "Electronics",
        stock: 20,
        tags: ["wearable", "ios"]
    },
    {
        _id: 5,
        name: "Keyboard",
        brand: "Logitech",
        price: 1200,
        category: "Accessories",
        stock: 80,
        tags: ["computer", "typing"]
    }
]);
```

## INSERT - Insert One Product

```javascript
db.products.insertOne({
    _id: 6,
    name: "Tablet",
    brand: "Lenovo",
    price: 20000,
    category: "Electronics",
    stock: 40,
    tags: ["mobile", "touch"]
});
```

## READ - Display All Products

```javascript
db.products.find().pretty();
```

## Comparison Operators

```javascript
db.products.find({ price: { $lt: 5000 } });

db.products.find({ price: { $gt: 10000 } });

db.products.find({ category: { $ne: "Electronics" } });
```

## AND Operator

```javascript
db.products.find({
    $and: [
        { category: "Electronics" },
        { price: { $lt: 50000 } }
    ]
});
```

## OR Operator

```javascript
db.products.find({
    $or: [
        { category: "Accessories" },
        { price: { $gt: 40000 } }
    ]
});
```

## IN Operator

```javascript
db.products.find({ tags: { $in: ["computer", "mobile"] } });
```

## ALL Operator

```javascript
db.products.find({ tags: { $all: ["audio", "music"] } });
```

## SIZE Operator

```javascript
db.products.find({ tags: { $size: 2 } });
```

## UPDATE - $set

```javascript
db.products.updateOne(
    { name: "Laptop" },
    { $set: { price: 52000 } }
);
```

## UPDATE - $inc

```javascript
db.products.updateOne(
    { name: "Keyboard" },
    { $inc: { stock: 10 } }
);
```

## UPDATE - $push

```javascript
db.products.updateOne(
    { name: "Smartwatch" },
    { $push: { tags: "premium" } }
);
```

## UPDATE - $pull

```javascript
db.products.updateOne(
    { name: "Headphones" },
    { $pull: { tags: "music" } }
);
```

## DELETE

```javascript
db.products.deleteOne({ name: "Keyboard" });
```

## SORT - Descending Order

```javascript
db.products.find().sort({ price: -1 });
```

## SKIP - Skip 2 Products

```javascript
db.products.find().skip(2);
```

## REGEX - Names Starting with S

```javascript
db.products.find({ name: /^S/ });
```

## AGGREGATION - Total Stock

```javascript
db.products.aggregate([
    {
        $group: {
            _id: null,
            totalStock: { $sum: "$stock" }
        }
    }
]);
```

## AGGREGATION - Count Products Per Category

```javascript
db.products.aggregate([
    {
        $group: {
            _id: "$category",
            count: { $sum: 1 }
        }
    }
]);
```

## OUTPUT:

<img width="1445" height="902" alt="image" src="https://github.com/user-attachments/assets/5758223c-1154-4eb1-9296-11db7f4c3cbd" />





<img width="487" height="375" alt="image" src="https://github.com/user-attachments/assets/b79ff5d7-4f37-4b7e-918c-e8de1aa401f7" />







<img width="427" height="742" alt="image" src="https://github.com/user-attachments/assets/1f98a677-63ca-4070-b7b6-7484d8829074" />






<img width="292" height="325" alt="image" src="https://github.com/user-attachments/assets/13892282-47da-455e-ab29-fd180afb23f5" />







<img width="462" height="168" alt="image" src="https://github.com/user-attachments/assets/ed521d73-d553-4710-abce-2e3c684655f2" />






<img width="635" height="600" alt="image" src="https://github.com/user-attachments/assets/2458b47a-5e04-479c-a24f-dac0018c850c" />









## RESULT:

The **CRUD Operations on the Products Collection using MongoDB** were implemented successfully. The product documents were created, retrieved, updated, and deleted using appropriate MongoDB commands, and the final changes were successfully verified in the Products collection.
