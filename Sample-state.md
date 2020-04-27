```javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "nosdoom",
        imageUrl: "http://psce.pw/RNTJV",
        zipCode: 94501,
        coachingRate: 80,
        isVerified: true,
        userDescription: "Heisman winner, NFL champion, future-HOF",
        coachingSports: [1],
        interestedSports: []        
      },
      2: {
        id: 2,
        username: "LikeMike23",
        imageUrl: "https://fadeawayworld.net/wp-content/uploads/2020/04/mj-yaco.jpg",
        zipCode: 28105,
        coachingRate: 150,
        isVerified: false,
        userDescription: "GOAT",
        coachingSports: [2, 6],
        interestedSports: [5]  
      },
      3: {
        id: 3,
        username: "avg_joe",
        imageUrl: "http://essexpaddle.com/wp-content/uploads/2018/10/AverageJoe.jpg",
        zipCode: 62901,
        coachingRate: null,
        isVerified: false,
        userDescription: "Just trying to be active",
        coachingSports: [],
        interestedSports: [1, 2, 3, 4, 6] 
      }
    },
    sports: {
      1: {
        id: 1,
        sport: "football"
      },
      2: {
        id: 2,
        sport: "basketball"
      },
      3: {
        id: 3,
        sport: "soccer"
      },
      4: {
        id: 4,
        sport: "tennis"
      },
      5: {
        id: 5,
        sport: "golf"
      },
      6: {
        id: 6,
        sport: "baseball"
      }
    },
    coachingSessions: {
      1: {
        sportId: 1,
        coachId: 2,
        playerId: 3
      },
      2: {
        sportId: 2,
        coachId: 2,
        playerId: 3
      },
      3: {
        sportId: 2,
        coachId: 1,
        playerId: 5
      },
    },
    coachSearch: {
    	searchSpec: {
    		sportId: 1,
    		duration: 1,
    		frequency: 3,
    		equipment: "not needed",
    		trainingDate: "today",
    		trainingTime: "Afternoon",
    		coachType: "Elite"
    	}
    }
    reviews: {
      1: {
        body: "Great coach, worked with me on perfecting my ft line dunks",
        rating: 5,
        authorId: 3,
        sportId: 2,
        coachId: 2
      },
      2: {
        body: "Practiced picks all day, too much running",
        rating: 4,
        authorId: 3,
        sportId: 1,
        coachId: 1
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    description: ["Sessions much have a description"],
    time: ["Please choose a time"]
  },
  session: { currentUserId: 3 }
}








