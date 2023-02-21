{
    entities: {
        users: {
            5: {
                id: 5,
                email: "ken@test.com",
                display_name: "Ken",
                title: "Software Engineer",
                status: "coding"
            },
            6: {
                id: 6,
                email: "tommy@test.com",
                display_name: "Tommy"
            },
            7: {
                id: 7,
                    email: "mike@test.com",
                    display_name: "Mike"
            },
            8: {
                id: 8,
                email: "Emily@test.com",
                display_name: "Emily"
            }
        },
        messages: {
            2: {
                id: 2,
                text: "Hey yo",
                author_id: 6,
                messagable_id: 5,
                messagable_type: "Channel"
            },
            3: {
                id: 3,
                text: "What's up",
                author_id: 5,
                messagable_id: 5,
                messagable_type: "Channel"
            }, 
            7: {
                id: 7,
                text: "How are you doing?",
                author_id: 8,
                messagable_id: 5,
                messagable_type: "Channel"
            }

        },
        workspaces: {
             1: {
                id: 1,
                name: 'workspace1',
                adminId: 2,
                // members: [1,2,3]
            },
            2: {
                id: 2,
                name: 'workspace2',
                adminId: 1,
                // members: [1,2]
            }
        },
        channels: {
            5: {
                id: 5,
                creator_id: 6,
                name: "General",
                topic: "General info and announcements",
                description: "Open to anyone"
            }, 
            9: {
                id: 9,
                creator_id: 5,
                name: "Trivia"
            }
        },
        groups: {
            3: {
                id: 3
            }, 
            11: {
                id: 11
            },
            12: {
                id: 12
            }
        }, 
    },
    ui: {
        modals: {
             editModalDisplayed: false,
             channelDetailsModalDisplayed: false,
             createChannelModalDisplayed: false,
             groupDetailsModalDisplayed: false,
             editChannelModalDisplayed: false,
             loading: true/false
        }
    },
    errors: {
        login: ["Incorrect username/password"],
        message: ["Message cannot be blank"],
        search: ["No users or channels found"]
    }, 
    session: { currentUserId: 5}
}