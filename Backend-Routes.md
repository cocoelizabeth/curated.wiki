# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
| HTTP Verb   	| Path                  	| Controller#Action 	| Used for                                                	|
|-------------	|-----------------------	|-------------------	|---------------------------------------------------------
| `GET`       	| `/api/users/new`      	| `users#new`       	| return an HTML signUp form                             	|
| `POST`      	| `/api/users`          	| `users#create`    	| create a new user                                       	|
| `GET`       	| `/api/users/:id`      	| `users#show`      	| display a specific user's profile and all of its dependent components(boards & pins)                      	|
| `GET`       	| `/api/users/:id/edit` 	| `users#edit`      	| return an HTML form for editProfile         	|
| `PATCH` 	| `/api/users/:id`      	| `users#update`    	| update a users profile                                  	|
| `DELETE`    	| `/api/users/:id`      	| `users#destroy`  	| delete a specific user's account                        	|

### `session`
| HTTP Verb 	| Path               	| Controller#Action 	| Used for                     	|
|-----------	|--------------------	|-------------------	|------------------------------	|
| `GET`     	| `/api/session/new` 	| `session#new`     	| return an HTML log in form 	|
| `POST`    	| `/api/session`     	| `session#create`  	| Log In                       	|
| `DELETE`  	| `/api/session`     	| `session#destroy`  	| Log Out                      	|

### `collections` (boards)
| HTTP Verb 	| Path                         	| Controller#Action 	| Used for                                        	|
|-----------	|------------------------------	|-------------------	|-------------------------------------------------	|
| `GET`     	| `/api/:user_id/boards`       	| `boards#index`    	| returns all of a users boards                   	|
| `GET`     	| `/api/boards/new`            	| `boards#new`      	| return an HTML createBoard form                 	|
| `POST`    	| `/api/users/:user_id/boards` 	| `boards#create`   	| create a new board on a specific user's profile 	|
| `GET`     	| `/api/:boards/:id`           	| `boards#show`     	| returns a specific board                        	|
| `GET`     	| `/api/:boards/:id/edit`      	| `boards#edit`     	| return an HTML form for editing a board         	|
| `PATCH`   	| `/api/boards/:id`            	| `boards#update`   	| update/edit a board                             	|
| `DELETE`  	| `/api/boards/:id`            	| `boards#destroy`  	| delete a specific user's account                	|

### `ideas` (pins)
| HTTP Verb 	| Path                          	| Controller#Action 	| Used for                                   	|
|-----------	|-------------------------------	|-------------------	|--------------------------------------------	|
| `GET`     	| `/api/ideas`                  	| `ideas#index`     	| returns all pins (discovery page)          	|
| GET'      	| `/api/ideas/:id`              	| `ideas#show`      	| returns a specific pin                     	|
| GET'      	| `/api/:user_id/ideas`         	| `ideas#index`     	| returns all of a users pins (profile page) 	|
| `GET`     	| `/api/ideas/new`              	| `ideas#new`       	| return an HTML createIdea form             	|
| `POST`    	| `/api/boards/:board_id/ideas` 	| `ideas#create`    	| create a new idea on a specific board      	|
| `GET`     	| `/api/ideas/:id`              	| `ideas#show`      	| display a spefic idea                      	|
| `GET`     	| `/api/:ideas/:id`             	| `ideas#edit`      	| return an HTML form for editing a board    	|
| `PATCH`   	| `/api/boards/:id`             	| `boards#update`   	| update/edit an idea                        	|
| `DELETE`  	| `/api/boards/:id`             	| `boards#destroy`  	| delete a specific user's account           	|
