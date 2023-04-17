```
{
    entities: {
        users: 
            1: {
                id: 1,
                phone: 1234567890,
                name: "John",
                forms: [1]
            }
        }

        forms: {
            1: {
                id: 1,
                name: "Birthday Party",
                user_id: 1,
                questions [1,2]
                // choosing not to include PIN
        }

        questions : {
            1 : {
                id: 1,
                prompt: "Email:",
                description: "this will help me track your response",
                type: "text",
                required: true,
                formId: 1
            },

            2: {
                id: 2,
                prompt: "Are you coming to my birthday?",
                description: "I would appreciate it",
                type: "radio",
                required: true,
                formId: 1
            }
        }

        responses : {
            1: {
                id: 1,
                response: "Jane",
                questionId: 1
            },

            2: {
                id: 2,
                response: "Yes",
                questionId: 2
            }
        }

        session : {
            userId: 1
        }
}
```