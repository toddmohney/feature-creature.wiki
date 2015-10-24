## feature-creature

![](http://www.homecinemachoice.com/sites/18/images/article_images_month/2012-07/universal%20monsters%20news%2001.jpg)

Welcome to our API

Feel free to dig around

## GET /products

#### Response:

- Status code 200
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
[{"name":"monsters","repoUrl":"http://monsters.com/repo.git"},{"name":"creatures","repoUrl":"ssh://creatures.com/repo.git"}]
```

## GET /products/:id/features

#### Captures:

- *id*: Product id

#### Response:

- Status code 200
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
["features",[["creatures",[["swamp-thing",[["vegetable-mind-control.feature",[]],["limb-regeneration.feature",[]]]],["wolfman",[["shape-shifting.feature",[]],["animal-instincts.feature",[]]]]]]]]
```

