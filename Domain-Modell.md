## user

- name
- email
- profilePicture
- birthYear
- occupation

## workshop

- title (String)
- sub-title (String)
- organizer (Array of user IDs which are creating the workshop)
- daterows[]
- description (String, Markdown)
- thumbnail (URL of an image in cloud storage)
- categories (array of categories)
- ratings[] (array of ratings)

## event

- price (in Euro)
- dates[] 
- notes (String, Markdown)
- privateLocation
- publicLocation
- minParticipants
- maxParticipants

## date

- startTime (in millis)
- endTime (in millis)

## booking

- paypal stuff (tbd)
- price (in Euro)
- ws-id
- event-id
- participants (number of tickets bought)
- user (user id of buyer)

## user

- full-name
- birthday (in the format YYYY-MM-DD eg 1997-07-16)
- occupation (ToDo: list possible content)
- profile-image (URL of an image in cloud storage)

## rating

- content (natural number [1, 5])
- composition
- clarity
- expertise
- goal-achievement
- text
- author (user id)