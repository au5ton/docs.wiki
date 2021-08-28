# GraphQL Basics

- Endpoint: `POST https://www.ratemyprofessors.com/graphql`

## Required Headers
- `Authorization: Basic {KEY}`, where "{KEY}" can be found in the HTML of every page on a line such as:

  ```html
  <script>
    // ...
    window.process = {}
    window.process.env = {/*...*/ "REACT_APP_GRAPHQL_AUTH":"dGVzdDp0ZXN0", /*...*/};
  </script>
  ```

## Search for a school

#### GraphQL Query
```graphql
query NewSearchSchoolsQuery(
  $query: SchoolSearchQuery!
) {
  newSearch {
    schools(query: $query) {
      edges {
        cursor
        node {
          id
          legacyId
          name
          city
          state
        }
      }
      pageInfo {
        hasNextPage
        endCursor
      }
    }
  }
}
```

#### GraphQL Variables
```graphql
{
    "query": {
        "text": "University of Houston"
    }
}
```

#### Response
```json
{
    "data": {
        "newSearch": {
            "schools": {
                "edges": [
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjA=",
                        "node": {
                            "city": "Houston",
                            "id": "U2Nob29sLTExMDk=",
                            "legacyId": 1109,
                            "name": "University of Houston",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjE=",
                        "node": {
                            "city": "Houston",
                            "id": "U2Nob29sLTQxMzQ=",
                            "legacyId": 4134,
                            "name": "University of Houston Downtown",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjI=",
                        "node": {
                            "city": "Victoria",
                            "id": "U2Nob29sLTQ1OTg=",
                            "legacyId": 4598,
                            "name": "University of Houston Victoria",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjM=",
                        "node": {
                            "city": "Katy",
                            "id": "U2Nob29sLTE3NjU2",
                            "legacyId": 17656,
                            "name": "University of Houston - Katy",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjQ=",
                        "node": {
                            "city": "Houston",
                            "id": "U2Nob29sLTQzMTk=",
                            "legacyId": 4319,
                            "name": "University of Houston - Clear Lake",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjU=",
                        "node": {
                            "city": "Austin",
                            "id": "U2Nob29sLTE4MDYw",
                            "legacyId": 18060,
                            "name": "University of Houston at Austin",
                            "state": "TX"
                        }
                    },
                    {
                        "cursor": "YXJyYXljb25uZWN0aW9uOjY=",
                        "node": {
                            "city": "Sugarland",
                            "id": "U2Nob29sLTE4MTcw",
                            "legacyId": 18170,
                            "name": "University of Houston College of Nursing",
                            "state": "TX"
                        }
                    }
                ],
                "pageInfo": {
                    "endCursor": "YXJyYXljb25uZWN0aW9uOjY=",
                    "hasNextPage": false
                }
            }
        }
    }
}
```

## Search a school for a professor

#### GraphQL Query
```graphql
query {
}
```

#### GraphQL Variables
```graphql
{
    "foo": "bar"
}
```

#### Response
```json
{
    "data": {}
}
```

## Get info for a professor

#### GraphQL Query
```graphql
query {
}
```

#### GraphQL Variables
```graphql
{
    "foo": "bar"
}
```

#### Response
```json
{
    "data": {}
}
```
