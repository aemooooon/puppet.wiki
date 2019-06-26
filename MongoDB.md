```javascript
mongo "mongodb+srv://cluster0-kiebx.mongodb.net/test" --username <username>

show dbs

use dbname

show collections

db.collectionsName.drop()

load("db.js")

db.colleciontsName.find().pretty()

db.collectionsName.insertOne({"title": "title", "year": 1974, "imdbid": "12345678"})

db.collectionsName.insertMany([{"title": "title", "year": 1974, "imdbid": "12345678"},{"title": "title", "year": 1974, "imdbid": "12345678"},{"title": "title", "year": 1974, "imdbid": "12345678"}],{"ordered": false})

db.movieDetails.find({"awards.wins": 2, "awards.nominations": 2}).pretty().count()

db.movieDetails.find({writers: ["Ethan Coen", "Joel Coen"]}).count()

db.movieDetails.find({"genres.1": "Western"}).count()

db.movieDetails.find({runtime: {$gt: 90, $lt: 120}}, {_id: 0, title:1, runtime: 1})

db.movieDetails.find({writers: {$in: ["Coen", "Joel Coen"]}}).count()

db.movieDetails.find({runtime: {$gt: 90}})

db.movieDetails.find({runtime: {$gt: 90}}, {_id: 0, title: 1, runtime: 1})

db.movieDetails.find({runtime: {$gt: 90, $lt: 120}}, {_id: 0, title: 1, runtime: 1})

db.movieDetails.find({runtime: {$gte: 90, $lte: 120}}, {_id: 0, title: 1, runtime: 1})

db.movieDetails.find({runtime: {$gte: 180}, "tomato.meter": 100}, {_id: 0, title: 1, runtime: 1})

db.movieDetails.find({rated: {$ne: "UNRATED"}}, {_id: 0, title: 1, rated: 1})

db.movieDetails.find({rated: {$in: ["G", "PG"]}}, {_id: 0, title: 1, rated: 1})

db.movieDetails.find({rated: {$in: ["G", "PG", "PG-13"]}}, {_id: 0, title: 1, rated: 1}).pretty()

db.movieDetails.find({rated: {$in: ["R", "PG-13"]}}, {_id: 0, title: 1, rated: 1}).pretty()

db.moviesDetails.find({mpaaRating: {$exists: true}})

db.moviesDetails.find({mpaaRating: {$exists: false}})

db.movieDetails.find({mpaaRating: null})

db.movieDetails.find({})

db.movies.find({viewerRating: {$type: "int"}}).pretty()

db.movies.find({viewerRating: {$type: "double"}}).pretty()

db.movieDetails.find({$or: [{"tomato.meter": {$gt: 95}},                               
                            {"metacritic": {$gt: 88}}]},
                     {_id: 0, title: 1, "tomato.meter": 1, "metacritic": 1})

db.movieDetails.find({$and: [{"tomato.meter": {$gt: 95}},                               
                            {"metacritic": {$gt: 88}}]},
                     {_id: 0, title: 1, "tomato.meter": 1, "metacritic": 1})

db.movieDetails.find({"tomato.meter": {$gt: 95},                               
                      "metacritic": {$gt: 88}},
                     {_id: 0, title: 1, "tomato.meter": 1, "metacritic": 1})

db.movieDetails.find({$and: [{"metacritic": {$ne: null}},
                             {"metacritic": {$exists: true}}]},
                          {_id: 0, title: 1, "metacritic": 1})

db.movieDetails.find({$and: [{"metacritic": null},
                             {"metacritic": {$exists: true}}]},
                     {_id: 0, title: 1, "metacritic": 1})

{$or: [{"watlev": {$eq: "always dry"}},{depth: {$eq :0}}]}
# How many documents in the ships.shipwrecks collection match either of the following criteria: watlev equal to "always dry" or depth equal to 0.

db.movieDetails.find({genres: {$all: ["Comedy", "Crime", "Drama"]}}, {_id: 0, title: 1, genres: 1}).pretty()

db.movieDetails.find({countries: {$size: 1}}).pretty() 
# 显示countries数组（仅仅包含一个子元素）
```