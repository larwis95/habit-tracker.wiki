Habit Tracker API documentation.

# Users
## GET `/api/users`
Gets the user based on the current session user_id.\
Return a JSON object that looks like:

```JSON
{
    "username": "(usernamedata)",
    "email": "(emaildata)",
    "id": "(userid)",
}
```
## POST `/api/users`
Creates a new user data. When used in javascript you should JSON.stringify an object that looks like this:
```JSON
{
    "username": "(usernamedata)",
    "email": "(emaildata)",
    "password": "(passworddata)"
}
```
## POST `/api/users/login`
Makes a post request to login a user. You should JSON.stringify a object that looks this:
```JSON
{
    "email": "(emaildata)",
    "password": "(passworddata)"
}
```

# Habits

## GET `/api/habits`
Makes a get request for all habits. Returns a JSON object that looks like this:
```JSON
[
	{
		"id": 1,
		"habit_name": "Read a book",
		"habit_description": "Read a book for 30 minutes",
		"user_id": 1,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	},
	{
		"id": 2,
		"habit_name": "Exercise",
		"habit_description": "Exercise for 45 minutes",
		"user_id": 1,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": "2021-05-01T00:00:00.000Z"
	},
	{
		"id": 3,
		"habit_name": "Meditate",
		"habit_description": "Meditate for 15 minutes",
		"user_id": 3,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	},
	{
		"id": 4,
		"habit_name": "Read a book",
		"habit_description": "Read a book for 30 minutes",
		"user_id": 2,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	},
	{
		"id": 5,
		"habit_name": "Exercise",
		"habit_description": "Exercise for 45 minutes",
		"user_id": 2,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	},
	{
		"id": 6,
		"habit_name": "Meditate",
		"habit_description": "Meditate for 15 minutes",
		"user_id": 4,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	}
]
```
Example usage in JavaScript:
```JavaScript
const getAllHabits = async () => {
  const response = await fetch('/api/habits');
  if (response.ok) {
    const habits = await response.json();
    return habits;
  } else {
    thrown new Error('Failed to get habits!');
  }
};
```

## GET `/api/habits/user`
Gets all habits based on current req.session.user_id, returns a JSON object:

```JSON
[
	{
		"id": 1,
		"habit_name": "Read a book",
		"habit_description": "Read a book for 30 minutes",
		"user_id": 1,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": null
	},
	{
		"id": 2,
		"habit_name": "Exercise",
		"habit_description": "Exercise for 45 minutes",
		"user_id": 1,
		"scheduled_date": "2021-06-01T00:00:00.000Z",
		"completed_date": "2021-05-01T00:00:00.000Z"
	},
]
```
Example usage in JavaScript:
```JavaScript
const getUserHabits = async () => {
  const response = await fetch('/api/habits/user');
  if (response.ok) {
    const habits = await response.json();
    return habits;
  } else {
    thrown new Error('Failed to get habits!');
  }
};
```
## GET `api/habits/:id`
Returns a habit based on habit id from the database. Returns a JSON object:
```JSON
{
	"id": 1,
	"habit_name": "Read a book",
	"habit_description": "Read a book for 30 minutes",
	"user_id": 1,
	"scheduled_date": "2021-06-01T00:00:00.000Z",
	"completed_date": null
}
```
Example usage in JavaScript:
```JavaScript
const getHabitById = async (id) => {
  const response = await fetch(`/api/habits/${id}`);
  if (response.ok) {
    const habits = await response.json();
    return habits;
  } else {
    thrown new Error('Failed to get habit!');
  }
};

const habit = getHabitById(1);
```

## POST `api/habits`
Creates a habit by supplying a JSON object that looks like:
```JSON
  {
    "habit_name": "Read a book",
    "habit_description": "Read a book for 30 minutes",
    "scheduled_date": "2021-06-01T00:00:00.000Z",
  }
```
user_id will be acquired from the req.session.user_id./

completed_date will by default be NULL.

Example usage in JavaScript:
```JavaScript
const handleCreateHabit = async (event) => {
  const habit_name = document.querySelector('#habitName').value;
  const habit_description = document.querySelector('#habitDescription').value;
  const dateText = document.querySelector('#habitDate').value;
  const scheduled_date = new Date(dateText);
  const response = await fetch('api/habits/', {
    method: 'POST',
    body: JSON.stringify({ habit_name, habit_description, scheduled_date }),
    headers: { "Content-Type": "application/json" }
  });
  if (response.ok) {
    console.log('Habit created!');
  }
};
```

## PUT `api/habits/:id`
PUT request to update values in a habit by habit id. Should pass a JSON object that modifies a habit field like:
```JSON
{
  "habit_description": "change the description"
}
```

Example usage in JavaScript:
```JavaScript
const updateHabitDescription = async (id) => {
  const habit_description = document.querySelector('#habitDescription').value;
  const response = await fetch(`api/habits/${id}`, {
   method: "PUT",
   body: JSON.stringify({ habit_description }),
   headers: { "Content-Type": "application/json" }
  });
  if (response.ok) {
    console.log('Habit description updated!');
  }
};
```

## DELETE `api/habits/:id`
DELETE request to delete a habit based on id.

Example JavaScript Usage:
```JavaScript
const deleteHabit = async (id) => {
  const response = await fetch(`api/habits/${id}`, {
   method: "DELETE",
  });
  if (response.ok) {
    console.log(`Deleted habit, ${id});
  }
};
```

# Pets
## GET `api/pets/`
GET request for all pets, returns a JSON Object:
```JSON
[
	{
		"id": 1,
		"pet_name": "Buddy",
		"pet_health": 5,
		"pet_state": 1,
		"user_id": 1
	},
	{
		"id": 2,
		"pet_name": "Charizard",
		"pet_health": 4,
		"pet_state": 2,
		"user_id": 2
	},
	{
		"id": 3,
		"pet_name": "Pikachu",
		"pet_health": 3,
		"pet_state": 3,
		"user_id": 3
	},
	{
		"id": 4,
		"pet_name": "Squirtle",
		"pet_health": 2,
		"pet_state": 4,
		"user_id": 4
	}
]
```
Example Usage in JavaScript:
```JavaScript
const getAllPets = async () =>
  const response = await fetch('/api/pets');
  if (response.ok) {
  const pets = await response.json();
  console.log(pets);
  } else {
  console.log('Could get pets!');
  }
};
```
## GET `api/pets/user`
GET request for the pet from the req.session.user_id, returns a JSON object:
```JSON
	{
		"id": 1,
		"pet_name": "Buddy",
		"pet_health": 5,
		"pet_state": 1,
		"user_id": 1
	}
```
Example usage in JavaScript:
```JavaScript
const getUserPet = async () =>
  const response = await fetch('/api/pets/user');
  if (response.ok) {
  const pets = await response.json();
  console.log(pets);
  } else {
  console.log('Couldn't get user pet!');
  }
};
```
## POST `api/pets`
POST request to create a pet, uses the req.session.user_id for the user_id field for the pet. Should pass a JSON object that looks like:
```JSON
  {
    "pet_name": "Buddy",
  },
```
pet_health is by default 5.
pet_state is by default 1.

Example usage in JavaScript:
```JavaScript
const createPet = async () => {
  const pet_name = document.querySelector('#petName").value
  const response = await fetch('api/pets/user', {
    method: 'POST',
    body: JSON.stringify({ pet_name }),
    headers: { "Content-Type": "application/json" }
  });
  console.log(`Successfully created pet ${pet_name}.`);
};
```
## PUT `api/pets`
PUT request to edit a pet's fields. Uses the req.session.user_id for the user_id. Should pass a JSON object that looks like:
```JSON
  {
    "pet_health": 4,
    "pet_state": 2
  },
```
Example usage in JavaScript:
```JavaScript
const updatePetHealth = async (health) => {
  const response = await fetch('api/pets', {
    method: 'PUT',
    body: JSON.stringify({ pet_health: health }),
    headers: { "Content-Type": "application/json" }
  });
  console.log(`Successfully updated pet health to ${health}.`);
};
```

## DELETE `api/pets`
DELETE request to remove a pet from the DB. Uses req.session.user_id to find the pet.

```JavaScript
const petDied = () => {
  const response = await fetch('api/pets', {
    method: 'DELETE'
  });
  if (response.ok) {
   console.log(`Oh no, the pet died!`);
  } else {
  console.log('Couldn't find pet');
  }
};
```

# Dates

## GET `api/dates`
Returns the current date in MM/dd/yyyy format. Uses date-fns for the formating. Should return a JSON string that looks like:
```JSON
"05/13/2024"
```
Example usage in JavaScript
```JavaScript
const getCurrentDate = async () => {
  const response = await fetch('api/dates');
  if (response.ok) {
    const date = response.json();
    return date;
  } else {
  throw new Error('Error getting date');
  }
};
```
## GET `api/dates/time`
Returns the current local time in 24:00 clock format using date-fns, should return a JSON string looking like:
```JSON
"00:52:17"
```
Example usage in JavaScript:
```JavaScript
const getCurrentTime = async () => {
  const response = await fetch('api/dates/time');
  if (response.ok) {
    const time = response.json();
    return time;
  } else {
  throw new Error('Error getting current time');
  }
};
```
## GET `api/dates/week`
Returns an array that contains the dates of the current week starting on Monday as day 1 at index[0]. Should return a JSON object looking like:
```JSON
[
	"2024-05-13T04:00:00.000Z",
	"2024-05-14T04:00:00.000Z",
	"2024-05-15T04:00:00.000Z",
	"2024-05-16T04:00:00.000Z",
	"2024-05-17T04:00:00.000Z",
	"2024-05-18T04:00:00.000Z",
	"2024-05-19T04:00:00.000Z"
]
```
Example usage in JavaScript:
```JavaScript
const getCurrentWeek = async () => {
  const response = await fetch('api/dates/week');
  if (response.ok) {
    const week = response.json();
    return week;
  } else {
  throw new Error('Error getting current week');
  }
};

const setMondayDate = async () => {
  const week = await getCurrentWeek();
  const monday = week[0];
  console.log(`Today is Monday the date is: ${monday}`);
};
```
## POST `api/dates/compare`
Creates a POST request to compare two dates. Using a JSON object with date1, and date2 as keys. The date1 is compared to date2 and if date1 is before the second date it returns true, if not it returns false. Example JSON object:
```JSON
{
	"date1": "05-06-2024",
	"date2": "05-07-2024"
}
```
Which will return:
```JSON
true
```
Example usage in JavaScript:
```JavaScript
const compareDates = async (date1, date2) => {
  const response = await fetch('api/dates/compare', {
    method: 'PUT',
    body: JSON.stringify({ date1, date2 }),
    headers: { "Content-Type": "application/json" }
  });
  if (response.ok) {
    const result = await response.json();
    return result;
  } else {
  throw new Error('Error comparing dates');
  }
};
```






    

  
  

      

