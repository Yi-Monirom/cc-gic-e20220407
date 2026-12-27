# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:** Yi-Monirom
- **Student ID:** e20220407
- **Learner Lab user name:** `voclabs/user5623389=YI_MONIROM`
- **Date completed:** 2026-12-27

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

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
   - The `Fruits` table uses a **composite primary key** made of the **partition key** (`name`) and the **sort key** (`color`). In DynamoDB, each item only needs a unique combination of partition key + sort key. Because `Apple / Red` and `Apple / Green` have different `color` values, they are two distinct items.

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
   - DynamoDB's REST API follows an RPC-style interface where operations like `GetItem` and `PutItem` are called by sending an HTTP `POST` request with the operation name in the target header and the parameters in the JSON request body. API Gateway translates the client's `GET /fruit/{name}?color=...` request into that `POST` request to DynamoDB.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?
   - A mapping template (written in VTL) transforms the incoming HTTP request into the exact JSON format that DynamoDB expects. In my `GET` mapping template:
     - `TableName` is hardcoded as `"Fruits"`.
     - `name` comes from the URL path parameter (`$input.params('name')`, e.g., `Grapes` in `/fruit/Grapes`).
     - `color` comes from the URL query string parameter (`$input.params('color')`, e.g., `Green` in `?color=Green`).

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
   - DynamoDB returned a `ValidationException`: *"One or more parameter values are not valid. The AttributeValue for a key attribute cannot contain an empty string value. Key: color"*. Because `color` is the sort key of the composite primary key, DynamoDB requires a non-empty value for both `name` and `color` to perform `GetItem`.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.
   - **Advantage:** Lower cost and lower latency because there is no server or Lambda function to manage, invoke, or pay for between API Gateway and DynamoDB.
   - **Limit:** Limited business logic — VTL mapping templates are harder to write and debug than Python/Node code, and you cannot easily perform complex validation, transformations, or calls to other services.

## Problems and how I solved them (optional)

- **`curl -I` returned `403 MissingAuthenticationTokenException`:** `curl -I` sends a `HEAD` request instead of `GET`, and I also used `Grape` (singular) and `{Grape}` in the URL. Switching to `curl -i` with `Grapes` (no curly braces) fixed the request.
- **`ValidationException` on `Key: color`:** Calling `/v1/fruit/Grapes` without `?color=Green` sent an empty sort key to DynamoDB. Passing `?color=Green` (just like `get_fruit.py` uses `params={'color': color}`) returned the item successfully.

## AI note (optional)

When my `curl` command returned `403 MissingAuthenticationTokenException`, the AI assistant pointed out that `curl -I` sends `HEAD` instead of `GET`, and that my item name was `Grapes` (plural) without `{}`. I tested `curl -i https://oxz1zlxes4.execute-api.us-east-1.amazonaws.com/v1/fruit/Grapes?color=Green` and verified that it returned HTTP `200` with the DynamoDB item.

## Clean up

- [ ] `FruitsAPI` deleted.
- [ ] `Fruits` table deleted.
