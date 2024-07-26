```js
{
    boards : {
        byId : {
            "board1" : {
                id : "board1",
                owner_id : "user1",
                name : "board 1",
                description : "......",
                lists : ["list1", "list2"],
            },
            "board2" : {
                id : "board2",
                owner_id : "user2",
                name : "board 2",
                description : "......",
                lists : ["list3", "list4"],
            }
        },
        allIds : ["board1", "board2"]
    },
    
    lists : {
        byId : {
            "list1" : {
                id : "list1",
                name : "list 1",
                board_id : "board1",
                description : "......",
                cards : ["card1", "card2"],
            },
            "list2" : {
                id : "list2",
                name : "list 1",
                board_id : "board1",
                description : "......",
                cards : ["card3", "card4"],
            }
        },
        allIds : ["list1", "list2"]
    },
    
    cards : {
        byId : {
            "card1" : {
                id : "card1",
                title : "Card 1",
                list_id : "list1",
                description : "......",
                card_tasks : ["task1", "task2"],
                comments : ["comment1", "comment2"]
            },
            "card2" : {
                id : "card2",
                title : "Card 1",
                list_id : "list1",
                description : "......",
                card_tasks : ["task3", "task4"],
                comments : ["comment3", "comment4", "comment5"]
            }
        },
        allIds : ["card1", "card2"]
    },
    
    card_tasks : {
        byId : {
            "task1" : {
                id : "task1",
                card_id : "card1",
                description : ".....",
                completed : false,
            },
            "task2" : {
                id : "task2",
                card_id : "card1",
                description : ".....",
                completed : false,
            },
            "task3" : {
                id : "task3",
                card_id : "card2",
                description : ".....",
                completed : false,
            },
            "task4" : {
                id : "task4",
                card_id : "card2",
                description : ".....",
                completed : false,
            },
            "task5" : {
                id : "task5",
                card_id : "card3",
                description : ".....",
                completed : false,
            },
        },
        allIds : ["task1", "task2", "task3", "task4", "task5"]
    },

    comments : {
        byId : {
            "comment1" : {
                id : "comment1",
                user_id : "user2",
                card_id : "card1",
                content : ".....",
                description : ".....",
            },
            "comment2" : {
                id : "comment2",
                user_id : "user2",
                card_id : "card1",
                content : ".....",
                description : ".....",
            },
            "comment3" : {
                id : "comment3",
                user_id : "user2",
                card_id : "card2",
                content : ".....",
                description : ".....",
            },
            "comment4" : {
                id : "comment4",
                user_id : "user2",
                card_id : "card2",
                content : ".....",
                description : ".....",
            },
            "comment5" : {
                id : "comment5",
                user_id : "user2",
                card_id : "card3",
                content : ".....",
                description : ".....",
            },
        },
        allIds : ["comment1", "comment2", "comment3", "comment4", "comment5"]
    },
    users : {
        byId : {
            "user1" : {
                id : "user1"
                username : "user1Name",
                email : "user@userdomain.com",
            },
            "user2" : {
                id : "user2"
                username : "user2Name",
                email : "user@userdomain.com",
            },
            "user3" : {
                id : "user3"
                username : "user3Name",
                email : "user@userdomain.com",
            }
        },
        allIds : ["user1", "user2", "user3"]
    }
}
```
