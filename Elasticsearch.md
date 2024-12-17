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

    https://localhost:9200

  **Kibana:**

    https://localhost:5601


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

---

Contributor: Ryan Cooke

Date: 12/15/24