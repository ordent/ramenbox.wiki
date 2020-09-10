### Get Collection Request

#### Selection with  field name
You can safely select the model from the database with their corresponding field name, example

##### Equal Search
```HTTP
?name=DimasSatrio
```
To find the data with the exact name.

##### Like Search
```HTTP
?name=$Dimas
```
To find the data with name Like %Dimas% operator (non case sensitive    )

##### More Than Search
```HTTP
?age=>5
```
To find the data with age more than 5
##### Less Than Search

```HTTP
?age=<5
```
To find the data with age less than 5

##### Between Search

```HTTP
?age=|a,b
```
To find the data between value a and b

##### In Search
```HTTP
?age=1,3,4,5
```
To find the data with age 1, 3, 4, 5 (you could use id as parameter too!)

##### Not Equal Search

```HTTP
?age=!5
```
To find all the data that is not aged 5


##### JSON Search
````HTTP
?age={a,b=}c
````
To find entity that have attributes age.a.b == c

##### Relation Search
````HTTP
?user^age=a
````
To find entity that have relation user with age == a

#### Paginate with limit and page
To paginate your returned data, you could use special request key `limit` and `page`, don't forget you couldn't use limit and page as your field name (Might change in the future)
```HTTP
?limit=10&page=5
```
#### Order result with orderBy
You could also order the result with special request key `orderBy`
```HTTP
?limit=10&page=5&orderBy=>name
```
Order By name Ascending
```HTTP
?limit=10&page=5&orderBy=>name,<id
```
Order By name Ascending, and then id Descending