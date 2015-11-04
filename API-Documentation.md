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
[{"name":"monsters","id":1,"repoUrl":"http://monsters.com/repo.git"},{"name":"creatures","id":2,"repoUrl":"ssh://creatures.com/repo.git"}]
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
{"forest":[{"forest":[{"forest":[{"forest":[],"label":"vegetable-mind-control.feature"},{"forest":[],"label":"limb-regeneration.feature"}],"label":"swamp-thing"},{"forest":[{"forest":[],"label":"shape-shifting.feature"},{"forest":[],"label":"animal-instincts.feature"}],"label":"wolfman"}],"label":"creatures"}],"label":"features"}
```

