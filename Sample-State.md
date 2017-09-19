```
{
  entities: {
    pix: {
      1: {
        id: 1,
        caption: "bluebirds like blueberries",
        author_id: 11,
        likes: 12,
        image_url: "urlfromassets",
        current_user_likes: false,
        /* BONUS 
        tags: ["fruits", "blueberry"],
        comment_ids: [1,10,15]
         */
      },
      2: {
        id: 2,
        caption: "bluebirds also like blue potatoes",
        author_id: 25,
        image_url: "anotherurlfromassets",
        likes: 45,
        current_user_likes: true
        /* BONUS 
        tags: ["fruits", "blueberry"],
        comment_ids: [1,10,15]
         */
      },
      3: {
        id: 3,
        caption: "mayhaps I will sleep for the winter",
        author_id: 25,
        image_url: "wowurlfromassets",
        likes: 16,
        current_user_likes: true
        /* BONUS 
        tags: ["fruits", "blueberry"],
        comment_ids: [1,10,15]
         */
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        followed_by: [1,2,3,15]
      }, 
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg", 
        followed_by: [12,3,14,22]
      }

    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pixForm: ["Form body cannot be blank"],
    uploadPix: ["Invalid picture form"]
  },
  session: {
    id: 57,
    username: "pixeluser",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```