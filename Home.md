# blog

## Diagram

```mermaid
graph LR
  subgraph blog
    Article[(ArticleTable)]
    User[(UserTable)]
    Storage[(PublishBucket)]
    API[[Api]]
    ArticleFunction
    UserFunction
    FileFunction
    ImageReduceFunction
    AuthClient
    GenerateFunction
    CDN[[Distribution]]
    ConsoleCDN[[ConsoleDistribution]]
    ConsoleBucket[(ConsoleBucket)]
  end

  subgraph uploader
    UploaderAPI[[API]]
  end

  Owner((Owner))
  Internet((Internet))

  Owner -- "read/post/update/publish" --> ConsoleCDN
  ConsoleCDN -- "post/update/publish" --> API
  ConsoleCDN -- "read" --> ConsoleBucket
  ArticleFunction --> Article
  UserFunction --> User
  API --> ArticleFunction
  API --> UserFunction
  API --->|get| FileFunction
  API -.- AuthClient
  AuthClient ---> IDProvider
  API -- publish --> GenerateFunction
  Article --> GenerateFunction
  User --> GenerateFunction
  FileFunction --->|put| Storage
  GenerateFunction --> Storage
  FileFunction --->|get| UploaderAPI
  Storage -.- CDN
  FileFunction --->|invoke| ImageReduceFunction
  Storage --> ImageReduceFunction
  ImageReduceFunction --> Storage
  CDN -- view--- Internet
```
## Table: User
### Schema
|AttrName|Type|Key  |
|--------|----|-----|
|Id      |S   |Hash |
|Attr    |S   |Range|
|Name    |S   |     |
### Attributes
* **Id**: User ID
* **Attr**: Always `Main`
* **Name**: Unique user name to be used in URL path
### Index: NameIndex
|AttrName|Key  |
|--------|-----|
|Name    |Hash |
## Table: Article
TODO

## URL path design
* **/{User:Id}**: Index
* **/{User:Id}/{Article:Id}**: Article
* **/files/{File:Key}/{File:Attr}.{File:Ext}**