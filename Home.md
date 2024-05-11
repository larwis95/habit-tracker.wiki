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



  

      

