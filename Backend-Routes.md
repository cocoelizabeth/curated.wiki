# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
| HTTP Verb   	| Path                  	| Controller#Action 	| Used for                                                	|
|-------------	|-----------------------	|-------------------	|---------------------------------------------------------	|
| `GET`       	| `/api/users/`         	| `users#index`     	| return the user information for the User search feature 	|
| `GET`       	| `/api/users/new`      	| `users#new`       	| return an HTML sign up form                             	|
| `POST`      	| `/api/users`          	| `users#create`    	| create a new user                                       	|
| `GET`       	| `/api/users/:id`      	| `users#show`      	| display a specific user's profile                       	|
| `GET`       	| `/api/users/:id/edit` 	| `users#edit`      	| return an HTML form for editing a user profile          	|
| `PATCH/PUT` 	| `/api/users/:id`      	| `users#update`    	| update a users profile                                  	|
| `DELETE`    	| `/api/users/:id`      	| `users#destroy`  	| delete a specific user's account                        	|

### `session`
| HTTP Verb 	| Path               	| Controller#Action 	| Used for                     	|
|-----------	|--------------------	|-------------------	|------------------------------	|
| `GET`     	| `/api/session/new` 	| `session#new`     	| return an HTML login up form 	|
| `POST`    	| `/api/session`     	| `session#create`  	| login                        	|
| `DELETE`  	| `/api/session`     	| `photos#destroy`  	| log out                      	|