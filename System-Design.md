## Login and Access Library

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/38b5f4df-3900-465b-9b7f-108c8e6276d1" />

### Summary

I chose a sequence diagram for this feature, as it clearly shows the order of interactions between React Native, the Django API, and the Database during authentication and library access. A component diagram was considered, however, it was rejected because I needed to show the sequence of interactions between each stage of the login process.

The React Native frontend is responsible for collecting the login details, validating user input and sending them to the Django backend API. 
The Django API handles authentication by verifying the user's credentials against the database and generating a JWT Token. 
Once the user is successfully authenticated, the token is used when requesting the user's books from the backend. This makes sure that users can access only books from their own accounts, improving both security and privacy in the application.


---

## Upload Books

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/5e9966e2-c0d6-46d5-89b0-1d740cfb39f3" />

### Summary
