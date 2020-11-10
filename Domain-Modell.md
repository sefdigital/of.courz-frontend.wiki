## user

- firstName
- lastName
- email
- profilePicture
- birthday (YYYY-MM-DD)
- occupation

## workshop

- title (String)
- subTitle (String)
- organizer (Array of user IDs which are creating the workshop)
- event[]
- description (String, Markdown)
- requirements (String, Markdown)
- material (String, Markdown)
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
- ws
- event (id)
- participants (number of tickets bought)
- user (user id of buyer)

## tickets

- name
- email
- booking (id)

## rating

- content (percent)
- composition 
- clarity
- expertise
- goalAchievement
- text
- author (user id)