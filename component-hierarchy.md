Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

***
+ `Navbar`
  + `LoginButtonIdComponent , SignUpButtonComponent`
     + `state: session`
  + `Main Component` 
      + `Header Component`
        + `Image Commponet`
          + `state: images`
  + `Main Feed Picture`
   + `Menu Component` 
     + `state : menu Item + images list` 
  + `signup Component`
 
***
+ `login`
 + `Session Component` 
      + `Login Component`
      + `Sign Up Component`
***
+ `Search Portion` 
 	+ `Search Component`
          + `state = new Images`
+ `Profile Status`
    + `Profile Pictures Component`
         + `state = UserId`
         + `Profile Status` 
              + `Profile Category Status`
              +  `state = UserId`
+ `Profile Home Feed`
         + `Profile Photo Menu`
           + `state = Images,UserId`
         + `Profile Photo Selection`	