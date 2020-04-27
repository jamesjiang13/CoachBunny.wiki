```javascript

{
  entities: {
    coaches: {
      1: {
        id: 1,
        username: "nosdoom",
        imageUrl: "http://psce.pw/RNTJV",
        zipCode: 94501,
        coachRate: 80,
        coachType: "value",
        coachDescription: "Heisman winner, NFL champion, future-HOF",
        coachingSports: [1]        
      },
      2: {
        id: 2,
        username: "LikeMike23",
        imageUrl: "https://fadeawayworld.net/wp-content/uploads/2020/04/mj-yaco.jpg",
        zipCode: 28105,
        coachRate: 150,
        coachType: "elite",
        coachDescription: "GOAT",
        coachingSports: [2, 6]
     	},
     },
    users:
      1: {
        id: 1,
        firstName: "Average",
        lastName: "Joe",
        imageUrl: "http://essexpaddle.com/wp-content/uploads/2018/10/AverageJoe.jpg",
        zipCode: 62901,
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
        userId: 3
      },
      2: {
        sportId: 2,
        coachId: 2,
        userId: 3
      },
      3: {
        sportId: 2,
        coachId: 1,
        userId: 5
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
      	id: 1,
        body: "Great coach, worked with me on perfecting my ft line dunks",
        rating: 5,
        userId: 3,
        sportId: 2,
        coachId: 2
      },
      2: {
        id: 2,
        body: "Practiced picks all day, too much running",
        rating: 4,
        userId: 3,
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
    time: ["Please choose a time"],
    equipment: ["Please choose an equipment check"]
  },
  session: { currentUserId: 3 }
}