### Client side URLs 


id |     URL             |     Component   |
---|---------------------|-----------------|
1  | '/'                 | a root route to the Home page with card list. CardList component is rendering
2  | '/calendar'         | MyCalendar component is rendering and sends users to the 
3  | '/statistics'       | Statistics component is rendering and sends userd to the graph
4  | '/login'            | LoginForm component is rendering for users to login

### Server side URLs

id |     URL             |     Component   |
---|---------------------|-----------------|
1  |'/api/v1/users'      |.get gives you the users from the Server/routes/users table and the .post will allow you to add the users |
2  |'/api/v1/activities' |.get gives us the list of existing activities from activities table |
3  |'/api/v1/records'    |.post gives us cardData data for Graph |