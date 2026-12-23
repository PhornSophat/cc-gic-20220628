# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** PHORN Sophath
- **Student ID:** `e20220628`
- **Learner Lab user name:** `PHORN_SOPHATH`
- **Date completed:** 23 December 2026

---

## 1. DynamoDB table
![Fruits table](images/01-dynamodb-table.png)

## 2. Table items
![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources
![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template
![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit
![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}
![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL
![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. **`Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**

   The table's primary key is composite: `Name` is the partition key and `Color` is the sort key. DynamoDB identifies an item by the combination of both key attributes, so `Apple / Red` and `Apple / Green` have different primary keys even though their `Name` values match.

2. **Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**

   `GET` is the HTTP method exposed by the REST API to its clients. The DynamoDB service API uses HTTP `POST` for its actions, including `GetItem`; API Gateway therefore translates the incoming `GET` into a `POST` to the DynamoDB `GetItem` action.

3. **What does a mapping template do? Use your GET template as the example: where does each value come from?**

   A mapping template transforms the client request into the JSON payload expected by the integrated service. In this GET template, `TableName` is the fixed value `Fruits`; `Key.Name.S` is taken from the `{name}` URL path parameter, and `Key.Color.S` comes from the `color` query-string parameter. The template marks both key values as DynamoDB strings.

4. **What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**

   API Gateway returned a `400 Bad Request` for the missing required `color` query parameter. The method request defines `color` as required, so API Gateway rejects the request before invoking the DynamoDB integration. The color is also necessary because it is the table's sort key.

5. **This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

   An advantage is that there is no application server or Lambda function to deploy, operate, or pay for; API Gateway can call DynamoDB directly. A limit is reduced flexibility: transformations and validation are constrained by API Gateway's mapping and integration features, making complex business logic and custom error handling harder than with a Lambda function.
