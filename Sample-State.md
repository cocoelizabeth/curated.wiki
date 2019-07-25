```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "cocoelizabeth",
        firstName: "coco",
        lastName: "kuntz",
        location: "New York, NY",
        profile_photo_url: null,
        collection_ids: [1,2,3,4,5,6,7,8,9],
        followers_ids: [2,3,4,5],
        followings_ids: [2, 3, 5],
        followed_collections_ids: [10, 13, 18, 22, 23],
        followed_topic_ids: [1,3,5,6,7,8,10]       
      },
      2: {
         id: 2,
        username: "bambiani",
        firstName: "bambi",
        lastName: "anivera",
        location: "New York, NY",
        profile_photo_url: null,
        collection_ids: [10,11,12,13,14,15,16,17,18,19],
        followers_ids: [1,3,4,5],
        followings_ids: [2, 3, 1],
        followed_collections_ids: [10, 13, 3, 6, 8, 27],
        followed_topic_ids: [1,3,5,6,7,8,10,4,2],
      }
      3: {
        id: 3,
        username: "valentina_rose",
        firstName: "valentina",
        lastName: "rose",
        location: "Austin, TX",
        profile_photo_url: null,
        collection_ids: [20,21,22,23,24,25,26,27],
        followers_ids: [1,3,4,5],
        followings_ids: [2, 3, 1],
        followed_collections_ids: [10, 13, 3, 6, 8, 27],
        followed_topic_ids: [1,2,3,4,5],
      }
    topics: {
      1: {
        id: 1,
        name: "interior design",
        collections_ids: [1,5,10,23,27],
        ideas_ids: [1,2,3,4,5,8,9,10,22,24,25,34,90],
      },
      2: {
        id: 2,
        name: "modern architechture",
        collections_ids: [1,2,3,4,5,21],
        ideas_ids: [1,2,3,4,5,8,9,10,11,12,13,14,15,22,24,25,34,90],
      },
      3: {
        id: 2,
        name: "fashion",
        collections_ids: [9,10,11,12],
        ideas_ids: [31,32,33,34,35,36,37,38,39,40,41],
      },
    },
    ideas: {
      1: {
        id: 1,
        title: "Kengo Kuma’s bathroom in Japan by John Pawson @johnpawson"
        source_url: "http://bit.ly/2XZdovc",
        current_collection_id: [1],
        user_id: [1]
        all_collection_ids: [1, 10, 23],
        saves: 3,
        topic_ids: [1,2,5]   
      },
      2: {
        id: 2,
        title: "Leopard Chairs"
        source_url: "http://bit.ly/2XZdovc",
        current_collection_id: [2],
        user_id: [2]
        all_collection_ids: [2, 11],
        saves: 2,
        topic_ids: [1]
      },
    },
    collections: {
      1: {
        id: 1,
        name: "// VINTAGE EDITORIAL",
        topic_id: [3],
        user_id: [1],
        ideas_ids: [1,2,3,4,5,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22],
      },
      2: {
        id: 2,
        name: "// HOUSE",
        topic_ids: [2],
        user_id: [1],
        ideas_ids: [23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47,],
      },
      3: {
        id: 3,
        name: "photo shoot inspo",
        topic_id: [3],
        ideas_ids: [100,101,102,103,104,105,106,107,108,109,110,111,112,113],
      },
    },
    ui: {
      loading: true / false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      createCollectionForm: ["Collection name cannot be blank"],
      createIdeaForm: ["{field.name} cannot be blank"],
      saveIdea: ["Psst, you have already saved that pin to {board.name}"],
    },
    session: { currentUserId: 25 }
  }
```