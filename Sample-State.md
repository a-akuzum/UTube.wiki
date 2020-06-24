```javascript
{  
    entities: {  
        users: {  
            1: {  
                id: 1,
                username: 'user1',
                email: 'user1@email.com'                 
            },  
            2: {  
                id: 2,
                username: 'user2',  
                email: 'user2@email.com'                 
            }  
        },  
        videos: {  
            11: {  
                id: 11,  
                uploaderId: 1,  
                title: 'How to become a millionaire',  
                description: 'Video about the ways become rich',
                video_url: "https://www.youtube.com/somevideo1"
            },  
            15: {  
                id: 15,  
                uploaderId: 2,  
                title: 'My v-log in Istanbul',  
                description: 'One day in greatest city',
                video_url: "https://www.youtube.com/somevideo2" 
            }  
        },  
        comments: {  
            18: {  
                id: 1,  
                authorId: 1,  
                commentableId: 15,  
                commentableType: 'Video',  
                body: 'It was great to see that beautiful city in ur vlog'  
            },  
            20: {  
                id: 2,  
                authorId: 2,  
                commentableId: 18,  
                commentableType: 'Comment',  
                body: 'Indeed amazing! Second vlog coming soon...'  
            }  
        },  
        likes: {  
            22: {  
                id: 1,  
                likerId: 1,  
                likeableId: 15,  
                likeableType: 'Video',  
            },  
            24: {  
                id: 2,  
                likerId: 2,  
                likeableId: 20,  
                likeableType: 'Comment',  
            }  
        }  
    },  
    ui: {
        loading: true/false
    },
    errors: {
        login: ['Incorrect username/password combination'],
        videoError: ['Video title cannot be blank']
    },
    session: {  
        currentUserId: 1  
    }  
} 