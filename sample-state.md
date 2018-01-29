```js
{
  entities:{
      images:{
        1:{
            id: 1
            title: Siesta,
            author_id : 1,
            url:"https://500px.com/photo/135575007/siesta-by-adrian-borda?ctx_page=1&from=gallery&galleryPath=29287971&user_id=1"
            like: 45,
            description: "There is photo description ",
            date_taken: "2015/04/12",
            category: "Animal",
            current_user_like: false
        }
        2:{
            id:2,
            title: color lips
            url:"https://500px.com/photo/5492162/colors-lips-by-st%C3%A9fan-bourson?ctx_page=1&from=gallery&galleryPath=29287971&user_id=13"
            author_id : 13,
            like: 34,
            description: "I took this photo when i was my 12 years old",
            date_taken: "2017/05/18",
            category: "uncategorized",
            current_user_like: true
        }
        3:{
            id:3,
            title: Dawn in the rice fields
            url:"https://500px.com/photo/129105809/dawn-in-the-rice-fields-by-tom-clancy?ctx_page=1&from=gallery&galleryPath=29287971&user_id=54"
            author_id : 54,
            like: 56,
            description: "another photo description",
            date_taken: "2017/08/12",
            category: "Abstract",
            current_user_like: true
        }
      }
      comment:{
          1:{
              id:1,
              body: "outstanding picture!",
              author_id:  54
              image_id: 1
          }
          2:{
              id:2,
              body: "Fantastic",
              author_id:  34
              image_id: 3
          }
          3:{
              id:3,
              body: "great work!",
              author_id:  34
              image_id: 2
          }
        }
      follows:{
          1:{
              id: 1,
              followee_id: 1,
              follower_id: 2
          }
          2:{
              id: 2,
              followee_id: 3,
              follower_id: 2
          }
          3:{
              id: 3,
              followee_id: 1,
              follower_id: 3
          }
      }
      user:{
        1:{
            id: 1,
            username:"kyaw",
            img_url: "https://500px.com/photo/225057553/magnus-by-jonas-wilhelmsen?ctx_page=1&from=gallery&galleryPath=29287971&user_id=10599609"
        }
        2:{
            id: 2,
            username:"jonas",
            img_url: "https://500px.com/photo/225057553/magnus-by-jonas-wilhelmsen?ctx_page=1&from=gallery&galleryPath=29287971&user_id=10599609"
        }
      }
    }
  ui:{
    loading: true/false
  }
  session:{
    id: 57,
    username: "heidi",
    img_url:"https://500px.com/photo/221261789/supermodel-by-heidi-j%C3%A4rvi?ctx_page=1&from=gallery&galleryPath=28416125&user_id=10599609"
  }
  errors:{
    login:  ["Invalid Password or Username"],
    comment: ["Comment body can't be blank"]
  }
}
```