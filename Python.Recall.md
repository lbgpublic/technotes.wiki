# F-strings
Good discussion of f-strings
https://realpython.com/python-f-strings/

# Functions
```python
def display_message(animal, food='cheese' ):
    print("hello", animal)
    print("eat", food)

display_message(food='chicken', animal='fish')
display_message('dog', 'fig')
display_message('sheep')
```
# Lists
```python
bicycles = ['trek', 'cannondale', 'redline', 'specialized']
```
```python
print(bicycles[1])
```
## Modify existing element
```python
bicycles[2] = "bianchi"
```
## Two methods for adding new elements
```python
bicycles.insert(1, 'salsa')
```
# Dictionaries
```python
alien_0 = {'colour': 'green', 'points': 5}

print(alien_0['colour'])
print(alien_0['points'])
```
## Adding new values
```python
alien_0 = {'color': 'green', 'points': 5}

alien_0['x_position'] = 0
alien_0['y_position'] = 25
```
## Deleteing a Value
```python
alien_0 = {'color': 'green', 'points': 5}

del alien_0['points']
```
## Looping Through a Dictionary
```
user_0 = {
    'username': 'efermi',
    'first': 'enrico',
    'last': 'fermi',
    }

for key, value in user_0.items():
    print(f"\nKey: {key}")
    print(f"Value: {value}")
```
you dont have to use key and value, you can use whatever you want, you could equally have used
```
for k, v in user_0.items()
```
to loop through just the keys use the keys method
```
favorite_languages = {
    'jen': 'python',
    'sarah': 'c',
    'edward': 'rust',
    'phil': 'python',
    }

for name in favorite_languages.keys():
    print(name.title())
```
And you can do the same for values
```
favorite_languages = {
    'jen': 'python',
    'sarah': 'c',
    'edward': 'rust',
    'phil': 'python',
    }

print("The following languages have been mentioned:")
for language in favorite_languages.values():
    print(language.title())
```
## Nesting, list of dictionaries
```python
alien_0 = {'color': 'green', 'points': 5}
alien_1 = {'color': 'yellow', 'points': 10}
alien_2 = {'color': 'red', 'points': 15}

aliens = [alien_0, alien_1, alien_2]

for alien in aliens:
    print(alien)
```
## Nesting, a list in a dictionairy
Store information about a pizza being ordered.
```
pizza = {
    'crust': 'thick',
    'toppings': ['mushrooms', 'extra cheese'],
    }

Summarize the order.
 print(f"You ordered a {pizza['crust']}-crust pizza "
    "with the following toppings:")

 for topping in pizza['toppings']:
    print(f"\t{topping}")
```
## Nesting: A dictionary in a dictionary. 
You can nest a dictionary in a dictionary but when you do it tends to get very complicated very quickly
```python
users = {
    'aeinstein': {
        'first': 'albert',
        'last': 'einstein',
        'location': 'princeton',
        },

    'mcurie': {
        'first': 'marie',
        'last': 'curie',
        'location': 'paris',
        },

    }

 for username, user_info in users.items():
     print(f"\nUsername: {username}")
     full_name = f"{user_info['first']} {user_info['last']}"
    location = user_info['location']

     print(f"\tFull name: {full_name.title()}")
    print(f"\tLocation: {location.title()}")
```