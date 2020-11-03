# Code and Translate Server

**Major System**

- Heroku
- Postgres
- Sequelize
- Node.js

**Packages**
- google translate api
- express
- sequelize
- google images

## Features

- Translate
- Code Server
- Searches
  - Wiki
  - Google Image
- Youtube Data API (get video info)

## Data Models

/models/code.js 

```
Code {
  hash : string (10),
  text : string = ‘’
}
```

## Error Codes

| Code | Message                    |
|:----:|:-------------------------- |
|  1   | "text is required"         |
|  2   | "failed to translate"      |
|  3   | "no such hash"             |
|  4   | "no such code"             |
|  5   | "code is required"         |
|  6   | "videoId is required"      |
|  7   | "failed to get video info" |
|  8   | "keyword is required"      |
|  9   | "failed to get image info" |

## Translate API

```
GET /?text=‘’ (todo: change to /isoFromText?text=‘’)
```

Return the iso of the text.

```
{ 
  iso : "en-US"
}
```

## Code API

Return the code by hash.

```
GET /code/:hash
```
if :hash == "hash", return a new hash for code.


```
POST /code/:hash
request.body = {code : text}
```
update the code by hash.

## Youtube Data API

```
GET /yt/:videoId
```

## Wiki

```
GET /wiki?keyword=
```

## Google Image Search

```
GET /gis?keyword=
```

###### tags: `code server` `sequelize` `heroku` `Node.js` `ORM`