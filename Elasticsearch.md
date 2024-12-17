## Overview

- Elasticsearch is a open-source search and analytics engine designed to store, search, and analyze large volumes of data in near real-time.
- Commonly used for: 
    1. Log Analytics
    2. Searching and retrieving documents or emails
    3. Analyzing business data such as sales trends or customer behavior
    4. Threat detection and incident response (SIEM)
    5. Monitoring infrastructure performance and application metrics

## Installation

**Install docker desktop**

[docker install](https://docs.docker.com/desktop/setup/install/windows-install/)

**Downloading elasticsearch and kibana**

In a file named docker-compose.yaml copy the following:


    version: '3.8'

    services:

       elasticsearch:

         image: elasticsearch:7.17.9

         ports:

           - '9200:9200'

         environment:

           - discovery.type=single-node

         ulimits:

           memlock:

             soft: -1

             hard: -1

       kibana:

         image: kibana:7.17.9

         ports:

           - '5601:5601'


**Install elasticsearch and kibana images**

- In your file explorer navigate to your docker-compose.yaml and open a terminal.
- Run the following command:

`docker compose up`

Now you should have a running container for both elasticsearch and kibana. Open Docker Desktop to see the container named after the file you composed in.

![image](https://github.com/user-attachments/assets/7f18348f-737b-4d82-a424-a57934617674)

Searching the following will show these processes:
    
  **Elasticsearch:**

    http://localhost:9200

  **Kibana:**

    http://localhost:5601


## Comparison to Relational Databases

- Databases are known as indexes
- Tables are known as patterns or types
- Rows are called documents
- Columns are called fields

## Basic CRUD operations using Kibana

- Navigate to Kibana (local host 5601)
- Click the three bars in the top left of the browser and scroll down to Dev Tools
- In the console:

      #Creating an index named product
      PUT product
    
      #Creating a document 
      POST product/_doc
      {
        "productId": 1,
        "name": "Mobile",
        "quantity": 1,
        "price":1000
      }

      #Assigning an id to a document
      PUT product/_doc/1
      {
        "productId": 1,
        "name": "Mobile",
        "quantity": 1,
        "price":1000
      }

      #Getting a specific document
      GET product/_doc/1

      #Update document 1 to have a price of 2000
      PUT product/_doc/1
      {
        "productId": 1,
        "name": "Mobile",
        "quantity": 1,
        "price":2000
      }

      #Deleting document 1
      DELETE product/_doc/1



## Match and Match-all 

      #Match All
      GET product/_search
      {
        "query": {
          "match_all": {}
        }
      }

      #Match
      GET product/_search
      {
        "query": {
          "match": {
            "name": {
              "query": "Mobile"
            }
          }
        }
      }


## Fuzzy Query

- Query responses that give similar matches. For example if you were to look something up in a modern search engine, missing a letter or some other form of spelling error, you would still likely get results of what you were looking for. This is done using fuzzy queries.

[Elasticsearch Fuzzy Query Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-fuzzy-query.html)

      GET product/_search
      {
        "query": {
          "fuzzy": {
            "name": {
              "value": "Moble"
            }
          }
        }
      }

- More information on specifying parameters can be found in the documentation linked above.
- An important parameter is "fuzziness" which determines how close results must be to what was typed.

## Fetching particular fields

      #"fields" are the fields you wish to be returned
      #"_source" is set to false to avoid all other parameters from being returned

      POST product/_search
      {
        "query": {
          "match": {
            "name": "Mobile"
          }
        },
        "fields": [
          "productId",
          "name"
        ],
        "_source": false
      }

## Implementing Edge N-Gram

- Edge N-Gram tokenizes words to be able to attribute multiple portions of words with the full word, e.g. SUN --> S, SU, SUN

**STEPS:**

1. Create an edge-ngram filter and analyzer on the index

       PUT product
       {
         "settings": {
           "analysis": {
             "filter": {
               "ngram_filter": {
                 "type": "edge_ngram",
                 "min_gram": 1,
                 "max_gram": 6
               }
             },
             "analyzer": {
               "ngram_analyzer": {
                 "type": "custom",
                 "tokenizer": "standard",
                 "filter": [
                   "lowercase",
                   "ngram_filter" ]
               }
             }
           }
         }
       }

2. Do a mapping of analyzer on top of the field which you want to create tokens or want auto suggestions.

       PUT product/_mapping 
       {
         "properties": {
           "name": {
             "type": "text",
             "analyzer": "ngram_analyzer"
           }
         }
       }

3. Put some documents in the index created

        PUT product/_doc/1
        {
          "productId": 1,
          "name": "Mobile",
          "quantity": 1,
          "price":1000
        }

4. Do an auto-suggest search

        GET product/_search
        {
          "query": {
            "match": {
              "name": {
                "query": "Mo",
                "analyzer": "standard"
              }
            }
          }
        }

- Running this operation should return a reference to the document with "name": "Mobile"


## Boolean Query

- Boolean queries take multiple queries classified as must, should, and must_not
- These queries are returned as Boolean values for each document and must be true for must queries, can be true for should queries...

[Boolean Query Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html)

      #Get all documents that do not have a price less than or 
      # equal to 5000 and has name tablet
      GET products/_search
      {
        "query": {
          "bool": {
            "must_not": [
              {"range": {
                 "price": {
                   "lte": 5000
                 }
              }}
            ],
            "filter": [
              {
                "term": {
                  "name": "tablet"
                }
              }
            ]
          }
        }
      }
---

Contributor: Ryan Cooke

Date: 12/15/24