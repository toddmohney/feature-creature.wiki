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
[
    {
        "name": "monsters",
        "id": 1,
        "repoUrl": "http://monsters.com/repo.git"
    },
    {
        "name": "creatures",
        "id": 2,
        "repoUrl": "ssh://creatures.com/repo.git"
    }
]
```

## POST /products

#### Request:

- Supported content types are:

    - `application/json`

- Example: `application/json`

```javascript
{
    "name": "creatures",
    "id": 2,
    "repoUrl": "ssh://creatures.com/repo.git"
}
```

#### Response:

- Status code 201
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
{
    "name": "creatures",
    "id": 2,
    "repoUrl": "ssh://creatures.com/repo.git"
}
```

## GET /products/:id/domain-terms

#### Captures:

- *id*: Product id

#### Response:

- Status code 200
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
[
    {
        "id": 1,
        "title": "mutation",
        "productID": 10,
        "description": "The genetic alteration granting monster powers"
    },
    {
        "id": 2,
        "title": "vampirism",
        "productID": 10,
        "description": "The disease affecting Vampires"
    }
]
```

## POST /products/:id/domain-terms

#### Captures:

- *id*: Product id

#### Request:

- Supported content types are:

    - `application/json`

- Example: `application/json`

```javascript
{
    "id": 2,
    "title": "monsterism",
    "productID": 10,
    "description": "The quality of being a monster"
}
```

#### Response:

- Status code 201
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
{
    "id": 2,
    "title": "monsterism",
    "productID": 10,
    "description": "The quality of being a monster"
}
```

## GET /products/:id/feature

#### Captures:

- *id*: Product id

#### GET Parameters:

- path
     - **Values**: */features/werewolf/transformation.feature, /features/swampthing/regeneration.feature*
     - **Description**: FeatureFile id (relative file path)


#### Response:

- Status code 200
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
{
    "description": "@some-feature-tag\nFeature: Slaying a Werewolf\n  As a Werewolf Hunter\n  So that I can collect my Reward\n  I want to slay a Werewolf\n\n  Scenario: Slaying a Werewolf in human form\n    Given I am a Werewolf Hunter\n    When I slay a Werewolf in human form\n    Then I collect a Reward from the Townspeople\n\n  Scenario: Slaying a Werewolf in wolf form\n    Given I am a Werewolf Hunter\n    When I attempt to slay a Werewolf in wolf form\n    Then I am brutally ripped limb from limb\n    And no Reward is collected",
    "featureID": "/features/werewolves/hunting.feature"
}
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
{
    "fileDescription": {
        "filePath": "features",
        "fileName": "features"
    },
    "forest": [
        {
            "fileDescription": {
                "filePath": "features/creatures",
                "fileName": "creatures"
            },
            "forest": [
                {
                    "fileDescription": {
                        "filePath": "features/creatures/swamp-thing",
                        "fileName": "swamp-thing"
                    },
                    "forest": [
                        {
                            "fileDescription": {
                                "filePath": "features/creatures/swamp-thing/vegetable-mind-control.feature",
                                "fileName": "vegetable-mind-control.feature"
                            },
                            "forest": []
                        },
                        {
                            "fileDescription": {
                                "filePath": "features/creatures/swamp-thing/limb-regeneration.feature",
                                "fileName": "limb-regeneration.feature"
                            },
                            "forest": []
                        }
                    ]
                },
                {
                    "fileDescription": {
                        "filePath": "features/creatures/wolfman",
                        "fileName": "wolfman"
                    },
                    "forest": [
                        {
                            "fileDescription": {
                                "filePath": "features/creatures/wolfman/shape-shifting.feature",
                                "fileName": "shape-shifting.feature"
                            },
                            "forest": []
                        },
                        {
                            "fileDescription": {
                                "filePath": "features/creatures/wolfman/animal-instincts.feature",
                                "fileName": "animal-instincts.feature"
                            },
                            "forest": []
                        }
                    ]
                }
            ]
        }
    ]
}
```

## GET /products/:id/user-roles

#### Captures:

- *id*: Product id

#### Response:

- Status code 200
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
[
    {
        "id": 1,
        "title": "monster maker",
        "productID": 10,
        "description": "A scientist responsible for creating abominable life forms."
    },
    {
        "id": 2,
        "title": "monster hunter",
        "productID": 10,
        "description": "A hunter specializing in the elimination of monsters."
    }
]
```

## POST /products/:id/user-roles

#### Captures:

- *id*: Product id

#### Request:

- Supported content types are:

    - `application/json`

- Example: `application/json`

```javascript
{
    "id": null,
    "title": "monster magnet",
    "productID": 10,
    "description": "A person or object which attracts monsters"
}
```

#### Response:

- Status code 201
- Headers: []

- Supported content types are:

    - `application/json`

- Response body as below.

```javascript
{
    "id": null,
    "title": "monster magnet",
    "productID": 10,
    "description": "A person or object which attracts monsters"
}
```
