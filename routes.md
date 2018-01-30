# API END POINT 

***

### `users`
+ `GET    /api/users` => return the user information for the search feature purposes
+ `POST   /api/users` => sign up

### `session`
+ `DELETE /api/session` => logout
+ `POST   /api/session` => login

### `comments`
+ `GET    /api/images/:image_id/comments` => return all comments for the image      
+ `POST   /api/images/:image_id/comments` => create comment for the image        
+ `GET    /api/images/:image_id/comments/:id/edit`=> edit comment for the image
+ `GET    /api/images/:image_id/comments/:id`=> show comment for the image
+ `PATCH  /api/images/:image_id/comments/:id`=> update comment for the image 
+ `PUT    /api/images/:image_id/comments/:id`=> update comment for the image
+ `DELETE /api/images/:image_id/comments/:id`=> delete comment for the image 

### `likes`
+ `POST   /api/images/:image_id/likes` => like image          
+ `DELETE /api/images/:image_id/likes/:id`=> dislike image

### `images`
+ `GET    /api/images` => get all images                         
+ `POST   /api/images` => upload new images                         
+ `GET    /api/images/:id/edit` => edit image information                   
+ `GET    /api/images/:id`=> get the image                      
+ `PATCH  /api/images/:id`=> update image information                      
+ `PUT    /api/images/:id`                        
+ `DELETE /api/images/:id`=> delete image 

### `follows`
+ `POST   /api/follows` => follows                      
+ `DELETE /api/follows/:id`=> unfollow


***
# FRONT END ROUTES

***
+ `/login`
+ `/signup`
+ `/hfeed/` => home feed
+ `/user/userId`/ => User Profile
+ `/user/image/new` => Upload new image
+ `/image/imageId/edit` => Edit image 
+ `/image/imageId/show` => Show the image
+ `/search/key/results` => Search Result
