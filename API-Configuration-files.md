API Configuration is written in a `.yaml` file and is loaded into the API at runtime. An API configuration hierarchy looks like the below

```
configuration
|
└───endpoint 1
|   |
│   └───method 1
|   |   |
│   |   └───destination 1
|   |   |
│   |   └───destination 2
|   |   |
│   |   └───destination 3
|   |
│   └───method 2
|       |
│       └───destination 1
|
└───endpoint 2
    |
    └───method 1
    |   |
    |   └───destination 1
    |
    └───method 2
        |
        └───destination 1
```