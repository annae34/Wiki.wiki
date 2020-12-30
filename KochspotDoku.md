# Add Book

Add a new Book to the Database. This contains the books meta-data

## Request

``` http
POST /api/books HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 170
Host: localhost:8080

{"reference":"testBookRef1","name":"test Book","categories":["Thai","Spicy"],"shelfNote":"irgendwo ueber dem Kühlschrank","author":"test author","imageName":"bookImage"}
```

## Request Body

    {"reference":"testBookRef1","name":"test Book","categories":["Thai","Spicy"],"shelfNote":"irgendwo ueber dem Kühlschrank","author":"test author","imageName":"bookImage"}

## Request Response Body

    {"reference":"testBookRef1","name":"test Book","categories":["Thai","Spicy"],"shelfNote":"irgendwo ueber dem Kühlschrank","author":"test author","imageName":"bookImage"}
