- GET `https://baza-podataka.herokuapp.com/quotes/` 

- POST `https://baza-podataka.herokuapp.com/quotes/create/`
  - required: token, `author` and one language (`en` or `sr`)
  - optional: `source` and other language

- POST `https://baza-podataka.herokuapp.com/quotes/update/` 
  - required: token, `_id`,`author` and one language (`en` or `sr`)

- DELETE: `https://baza-podataka.herokuapp.com/quotes/delete/`
  - required: token and `_id`

- POST `https://baza-podataka.herokuapp.com/quotes/rate/`
  - required: `_id` and `newRating`