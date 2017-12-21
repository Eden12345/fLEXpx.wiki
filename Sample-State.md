Note: Does signedIn not need to be nested under "entities" even though it hits the database?

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "eden",
        img_url: "",
        liked_photo_ids: [2]
      }
      2: {
        id: 2,
        username: "demo_user",
        profile_image: "",
        liked_photo_ids: [1]
      },
      3: {
        id: 3,
        username: "alien_person",
        profile_image: "",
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
  signedIn: {
    loading: false
    id: null,
    username: null,
    profileImage: null,
    bannerImage: null
  },
  errors: {
    login: ["Incorrect username/password combination"],
    uploadImage: ["There was an error uploading your image"]
  }
}
```