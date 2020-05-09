```javascript
Object {
  coachingSessions: {
    1: {
      coach: {
        firstName: "Pat"
        lastName: "Barrett"
        sport: "football"
      },
      coachId: 10
      id: 1
      sportId: 1
      trainingDate: "2020-07-05T10:00:00.000Z",
      trainingDescription: "Just need some simple help cleaning up my route running"
      trainingDuration: 60
      trainingRate: 25
      userId: 1
    }
    3: {
      coach: {
        firstName: "Connie"
        lastName: "Gardner"
        sport: "basketball"
      }
      coachId: 4
      id: 3
      sportId: 2
      trainingDate: "2020-07-29T12:00:00.000Z"
      trainingDescription: "I want to work on my ball handles"
      trainingDuration: 30
      trainingRate: 20
      userId: 1
    }
    10: {
      coach: {
        firstName: "Mia"
        lastName: "Hamm"
        sport: "soccer"
      }
      coachId: 19
      id: 10
      sportId: 3
      trainingDate: "2020-05-23T11:00:00.000Z"
      trainingDescription: "'need to work on this'"
      trainingDuration: 90
      trainingRate: 250
      userId: 1
    }
  }
  entities: {
    user: {
      1: {
        emailAddress: "demo@demo.com"
        firstName: "Demo"
        id: 1
        imageUrl: null
        lastName: "User"
        zipCode: "95070"
      }
    }
  }
  errors: {
    session: []
  }
  search: {
    searchParams: {}
    searchResults: {
    searchResults:
      1: {
        coach: {
          firstName: "Steve"
          lastName: "Nash"
        }
        coachId: 1
        coachingRate: 120
        duration: 30
        eliteCoach: true
        equipment: true
        id: 1
        sportId: 2
      },
      4: {
        coach: {
          firstName: "Connie"
          lastName: "Gardner"
        }
        coachId: 4
        coachingRate: 20
        duration: 30
        eliteCoach: false
        equipment: true
        id: 4
        sportId: 2
      }
      13: {
        coach: {
          firstName: "Ed"
          lastName: "Waters"
        }
        coachId: 13
        coachingRate: 40
        duration: 45
        eliteCoach: false
        equipment: true
        id: 5
        sportId: 2
      }
    }
  }
  session: {
    currentUserId: 1
  }
  ui: {
    modal: {}
  }
}