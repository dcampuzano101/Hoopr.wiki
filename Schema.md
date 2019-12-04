### Users
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


### Businesses
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key,      	|
| name          	| string    	| not null,  	                |
| owner_id              | integer       | not null, indexed, foreign key|
| email           	| string    	| not null,             	|
| telephone      	| integer    	|                       	|
| website        	| string    	|                       	|
| address       	| string  	|                       	|

* index on id, unique: true
* index on owner_id, unique: true


### Reviews

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key, indexed	|
| business_id 	| integer   	| not null, foreign key, indexed 	|
| user_id     	| integer   	| not null, foreign key, indexed 	|
| rating      	| integer   	| not null                       	|
| body        	| text      	| not null                       	|
| photo_url   	| string    	|                                	|

* index on id, unique: true
* index on business_id, refers to businesses table
* index on user_id, refers to users table