```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "eden",
        img_url: "",
        uploaded_photo_ids: [1],
        liked_photo_ids: [2]
      }
      2: {
        id: 2,
        username: "demo_user",
        profile_image: "",
        uploaded_photo_ids: [2,3],
        liked_photo_ids: [1]
      },
      3: {
        id: 3,
        username: "alien_person",
        profile_image: "",
        uploaded_photo_ids: [],
        liked_photo_ids: [1,2]
      }
    photos: {
      1: {
        id: 1,
        title: "",
        image: "",
        uploader_id: 1,
        liker_ids: [2,3]
      },
      2: {
        id: 2,
        title: "",
        image: "",
        uploader_id: 2,
        liker_ids: [1,3]
      },
      3: {
        id: 3,
        title: "",
        image: "",
        uploader_id: 2,
        liker_ids: []
      }
    }
  },
  session: {
    currentUser: {
      id: 1,
      username: "eden"
    }
  },
  errors: {
    login: [],
    uploadImage: ["There was an error uploading your image"]
  }
}
```