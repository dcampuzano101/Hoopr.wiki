### Users
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| username        	| string    	| not null, indexed, unique 	|
| email           	| string    	| not null, indexed, unique 	|
| first_name        	| string    	| not null, 	                |
| last_name           	| string    	| not null, 	                |
| password_digest 	| string    	| not null                  	|
| zip_code        	| integer    	| not null, 	                |
| birthday           	| string    	|                            	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


### Businesses
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| name          	| string    	| not null,  	                |
| owner_id              | integer       | not null, indexed, foreign key|
| email           	| string    	| not null,             	|
| price_range          	| string    	| not null,             	|
| latitude           	| float    	| not null,             	|
| longitude           	| float    	| not null,             	|
| telephone      	| integer    	|                       	|
| website        	| string    	|                       	|
| address       	| string  	|                       	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

* index on id, unique: true
* index on owner_id, unique: true


### Reviews

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| business_id 	| integer   	| not null, foreign key, indexed 	|
| user_id     	| integer   	| not null, foreign key, indexed 	|
| rating      	| integer   	| not null                       	|
| body        	| text      	| not null                       	|
| photo_url   	| string    	|                                	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

* index on id, unique: true
* index on business_id, refers to businesses table
* index on user_id, refers to users table

### Categories

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| category_type	| string   	| not null                      	|
| created_at    | datetime  	| not null                  	        |
| updated_at    | datetime  	| not null                  	        |

### Business Categories

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| category_id	| integer   	| not null                     	        |
| business_id	| string   	| not null                     	        |
| created_at    | datetime  	| not null                  	        |
| updated_at    | datetime  	| not null                  	        |

* index on category_id, refers to categories table
* index on business_id, refers to businesses table