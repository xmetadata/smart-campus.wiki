```
# Create resource managers
class PersonList(Resource):
    def get():
        pass
    ...

class PersonDetail(Resource):
    def get():
        pass
    ...

# Create the API object
api = Api(app)
api.route(PersonList, 'person_list', '/persons')
api.route(PersonDetail, 'person_detail', '/persons/<int:id>')

# Start the flask loop
if __name__ == '__main__':
    app.run()
```

This example provides the following API structure:

URL | method | endpoint | Usage
------ | ------ | ------ | ------
/persons | GET | person_list |Get a collection of persons
/persons | POST | person_list | Create a person
/persons/<int:person_id> | GET | person_detail | Get person details
/persons/<int:person_id> | PATCH | person_detail | Update a person
/persons/<int:person_id> | DELETE | person_detail | Delete a person