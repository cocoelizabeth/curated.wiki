# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
| HTTP Verb   	| Path                  	| Controller#Action 	| Used for                                                	|
|-------------	|-----------------------	|-------------------	|---------------------------------------------------------
| `GET`       	| `/users/new`      	| `users#new`       	| return an HTML signUp form                             	|
| `POST`      	| `/users`          	| `users#create`    	| create a new user                                       	|
| `GET`       	| `/users/:id`      	| `users#show`      	| display a specific user's profile and all of its dependent components(boards & pins)                      	|
| `GET`       	| `/users/:id/edit` 	| `users#edit`      	| return an HTML form for editProfile         	|
| `PATCH` 	| `/users/:id`      	| `users#update`    	| update a users profile                                  	|
| `DELETE`    	| `/users/:id`      	| `users#destroy`  	| delete a specific user's account                        	|

### `session`
| HTTP Verb 	| Path               	| Controller#Action 	| Used for                     	|
|-----------	|--------------------	|-------------------	|------------------------------	|
| `GET`     	| `/session/new` 	| `session#new`     	| return an HTML log in form 	|
| `POST`    	| `/session`     	| `session#create`  	| Log In                       	|
| `DELETE`  	| `/session`     	| `session#destroy`  	| Log Out                      	|

### `collections` (boards)
| HTTP Verb 	| Path                         	| Controller#Action 	| Used for                                        	|
|-----------	|------------------------------	|-------------------	|-------------------------------------------------	|
| `GET`     	| `/:user_id/boards`       	| `boards#index`    	| returns all of a users boards                   	|
| `GET`     	| `/boards/new`            	| `boards#new`      	| return an HTML createBoard form                 	|
| `POST`    	| `/users/:user_id/boards` 	| `boards#create`   	| create a new board on a specific user's profile 	|
| `GET`     	| `/:boards/:id`           	| `boards#show`     	| returns a specific board                        	|
| `GET`     	| `/:boards/:id/edit`      	| `boards#edit`     	| return an HTML form for editing a board         	|
| `PATCH`   	| `/boards/:id`            	| `boards#update`   	| update/edit a board                             	|
| `DELETE`  	| `/boards/:id`            	| `boards#destroy`  	| delete a specific user's account                	|

### `ideas` (pins)
| HTTP Verb 	| Path                          	| Controller#Action 	| Used for                                   	|
|-----------	|-------------------------------	|-------------------	|--------------------------------------------	|
| `GET`     	| `/ideas`                  	| `ideas#index`     	| returns all pins (discovery page)          	|
| GET'      	| `/ideas/:id`              	| `ideas#show`      	| returns a specific pin                     	|
| GET'      	| `/:user_id/ideas`         	| `ideas#index`     	| returns all of a users pins (profile page) 	|
| `GET`     	| `/ideas/new`              	| `ideas#new`       	| return an HTML createIdea form             	|
| `POST`    	| `/boards/:board_id/ideas` 	| `ideas#create`    	| create a new idea on a specific board      	|
| `GET`     	| `/ideas/:id`              	| `ideas#show`      	| display a spefic idea                      	|
| `GET`     	| `/:ideas/:id`             	| `ideas#edit`      	| return an HTML form for editing a board    	|
| `PATCH`   	| `/boards/:id`             	| `boards#update`   	| update/edit an idea                        	|
| `DELETE`  	| `/boards/:id`             	| `boards#destroy`  	| delete a specific user's account           	|
