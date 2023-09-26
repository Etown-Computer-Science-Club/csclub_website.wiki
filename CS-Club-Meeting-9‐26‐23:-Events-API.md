## Before you begin, make sure to pull changes from the Git repository (using Github Desktop?)

### Part 1: Create a `/events/{id}` PUT Route

In this section, you'll create a PUT route that updates an existing event based on its ID.

#### Steps:

1. **Update Your Code File**: Open the `events.py` file where your routes are defined.
2. **Add a New PUT Route**: Below the existing `add_event()` function, let's add a new route. This route will be responsible for updating a single event based on its ID.

    ```python
    @events_bp.route('/events/<int:event_id>', methods=['PUT'])
    def update_event(event_id):
        event = next((item for item in events if item['id'] == event_id), None)
        if event is None:
            return jsonify({"error": "Event not found"}), 404

        update_data = request.json
        event.update(update_data)

        return jsonify(event)
    ```

    - **Explanation**:
        - `@events_bp.route('/events/<int:event_id>', methods=['PUT'])`: This line defines a new route that listens for PUT requests and expects an `event_id` as a parameter.
        - The `event` is searched in the `events` list.
        - If the `event` is not found, a 404 error is returned.
        - `update_data = request.json`: This line extracts the JSON data from the incoming request.
        - `event.update(update_data)`: This line updates the event with the new data.
        - The updated `event` is returned in JSON format.

3. **Save the File**: Make sure to save your changes.

---

### Explanation of `event.update`:

In Python, dictionaries have an `update()` method that takes another dictionary as an argument and updates the dictionary with elements from the given dictionary. If a key in the original dictionary doesn't exist, it will be added to the dictionary. If a key already exists, its value is updated.

Here is a simple example:

```python
original_dict = {'a': 1, 'b': 2}
update_dict = {'b': 3, 'c': 4}
original_dict.update(update_dict)
print(original_dict)
```

Output:

```plaintext
{'a': 1, 'b': 3, 'c': 4}
```

In the `update_event()` function, `event.update(update_data)` updates the `event` dictionary with data from `update_data`.

---

#### Testing:

1. **Run Your Flask App**: If it's not already running, start your Flask application.
2. **Open Postman**: Launch Postman or any API testing tool.
3. **Create a PUT Request**: In Postman, create a new PUT request and set the URL to `http://localhost:8000/events/1` to update the event with ID 1.
4. **Set JSON Body**: Go to the "Body" tab in Postman, select "raw" and "JSON", and then enter the JSON data for updating the event. For example:

```json
{
	"name": "Updated Event",
	"description": "This is an updated event",
	"startDate": "2023-10-01 19:00",
	"endDate": "2023-10-01 20:00",
	"location": "E281"
}
```

5. **Send the Request**: Click the "Send" button.
6. **Check the Output**: You should see the updated JSON data for the event with ID 1.

---

### Part 2: Validate Data for POST and PUT Requests

In this section, you will add data validation for the new event information coming from the POST/PUT request using simple `if` statements.

#### Steps:

1. **Update the POST and PUT Routes**: In the `add_event()` and `update_event()` functions, add `if` statements to check if all the necessary fields are present in the request data.

    Update the `add_event()` function:

    ```python
    @events_bp.route('/events', methods=['POST'])
    def add_event():
        new_event = request.json

        if 'name' not in new_event:
            return jsonify({"error": "Missing name property"}), 400
        elif 'description' not in new_event:
            return jsonify({"error": "Missing description property"}), 400
        elif 'startDate' not in new_event:
            return jsonify({"error": "Missing startDate property"}), 400
        elif 'endDate' not in new_event:
            return jsonify({"error": "Missing endDate property"}), 400
        elif 'location' not in new_event:
            return jsonify({"error": "Missing location property"}), 400

        # Assign a new ID and append the event as before
        new_event['id'] = max([e['id'] for e in events]) + 1
        events.append(new_event)

        return jsonify(new_event), 201
    ```

    Update the `update_event()` function:

    ```python
    @events_bp.route('/events/<int:event_id>', methods=['PUT'])
    def update_event(event_id):
        event = next((item for item in events if item['id'] == event_id), None)
        if event is None:
            return jsonify({"error": "Event not found"}), 404

        update_data = request.json

        if 'name' not in update_data:
            return jsonify({"error": "Missing name property"}), 400
        elif 'description' not in update_data:
            return jsonify({"error": "Missing description property"}), 400
        elif 'startDate' not in update_data:
            return jsonify({"error": "Missing startDate property"}), 400
        elif 'endDate' not in update_data:
            return jsonify({"error": "Missing endDate property"}), 400
        elif 'location' not in update_data:
            return jsonify({"error": "Missing location property"}), 400

        event.update(update_data)

        return jsonify(event)
    ```

    - **Explanation**:
        - Before processing the event data, the code checks if all the required fields are present in the `new_event` or `update_data`.
        - If a field is missing, it immediately returns an error message with a 400 status code.

2. **Save the Files**: Make sure to save your changes.

#### Testing:

Using Postman, try sending a POST or PUT request with missing fields. You should see an error message with a 400 status code.

---

### Refactoring

#### Steps:

1. **Create a Validation Class**: In a new file, `validator.py`, let’s create a class called `Validator` to handle the validation based on the given schema.

    ```python
    class Validator:
        def __init__(self, schema):
            self.schema = schema

        def validate(self, data):
            # Check for missing or unexpected fields
            for field in data:
                if field not in self.schema:
                    return False, f"Unexpected field found: {field}"
            for field, properties in self.schema.items():
                if properties.get('required') and field not in data:
                    return False, f"Missing property: {field}"
            return True, ""
    ```

-   **Explanation**:
    -   The `Validator` class is initialized with a `schema`.
    -   The `validate` method performs two main checks:
        1. It first iterates through each field in the provided `data` and checks the following:
            - If a field is present in the `data` but is not listed in the `schema`, it's considered as an unexpected field. The method returns `False` along with a message indicating the unexpected field.
        2. It then iterates through each field in the `schema` and checks the following:
            - If a field is marked as `required` in the `schema` but is not present in the `data`, it’s considered as a missing field. The method returns `False` along with a message indicating the missing field.
    -   If all checks pass (no unexpected or missing fields), it returns `True`.

This process ensures that the data adheres to the expected structure as defined in the `schema`, providing robust validation for the incoming data.

2. **Define the Schema for Event Data**: Define a schema for the event data that specifies which fields are required. Place this above the event functions.

```python
EVENT_SCHEMA = {
    'name': {'required': True},
    'description': {'required': True},
    'startDate': {'required': True},
    'endDate': {'required': True},
    'location': {'required': True}
}
```

3. **Use the Validation Class in POST and PUT Routes**: In the `add_event()` and `update_event()` functions, create an instance of the `Validator` class and call the `validate` method to validate the incoming data.
   Create an instance of the Validator class with the schema:

    ```python
    # at the top of the file
    from validator import Validator

    # above the event functions
    validator = Validator(EVENT_SCHEMA)
    ```

    Update the `add_event()` and `update_event()` functions:

    ```python
    @events_bp.route('/events', methods=['POST'])
    def add_event():
        new_event = request.json

        is_valid, message = validator.validate(new_event)
        if not is_valid:
            return jsonify({"error": message}), 400

        # Assign a new ID and append the event as before
        new_event['id'] = max([e['id'] for e in events]) + 1
        events.append(new_event)

        return jsonify(new_event), 201

    @events_bp.route('/events/<int:event_id>', methods=['PUT'])
    def update_event(event_id):
        update_data = request.json

        is_valid, message = validator.validate(update_data)
        if not is_valid:
            return jsonify({"error": message}), 400

        event = next((item for item in events if item['id'] == event_id), None)
        if event is None:
            return jsonify({"error": "Event not found"}), 404

        event.update(update_data)

        return jsonify(event)
    ```

    - **Explanation**:
        - An instance of the `Validator` class is created with the `EVENT_SCHEMA`.
        - The `validate` method is called with the `new_event` or `update_data` to validate the data.
        - If the data is not valid, an error message is returned with a 400 status code.

4. **Save the File**: Make sure to save your changes.

5. **Test the New Validator Class**: Using Postman, try sending a POST or PUT request with missing fields. You should still see an error message with a 400 status code.

By using this approach, you now have a flexible and reusable validation system. In the future, you can easily extend the `Validator` class to handle more complex validation rules, such as checking data types, minimum and maximum values, and more.

6. **Create a PR**: Create a pull request with the changes you made in this section.
