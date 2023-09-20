## Watch the following video:
* [What is an API (in 5 minutes)](https://www.youtube.com/watch?v=ByGJQzlzxQg&ab_channel=AaronJack)

## Today, you'll accomplish the following:
1. Creating a GET route to fetch details of a single event based on its ID.
2. Creating a POST route to add a new event to our list.

---

## Part 1: Create a GET Route for Single Event

### Acceptance Criteria (AC):

1. Create a new GET route `/events/{id}`
2. The route should return JSON data for the event with the corresponding ID

### Steps:

1. **Open Your Code File**: Open the `app.py` file where your Flask application is defined.

2. **Add a New Route**: Below the existing `get_events()` function, let's add a new route. This route will be responsible for fetching a single event based on its ID.

    ```python
    @app.route("/events/<int:event_id>")
    def get_single_event(event_id):
        event = next((item for item in events if item['id'] == event_id), None)
        if event is None:
            return jsonify({"error": "Event not found"}), 404
        return jsonify(event)
    ```
    - **Explanation**: 
        - `@app.route("/events/<int:event_id>")`: This line defines a new route where `<int:event_id>` means that this route expects an integer parameter named `event_id`.
        - `event = next((item for item in events if item['id'] == event_id), None)`: This line searches for an event with the given ID.
        - `if event is None`: Checks if the event was found. If not, returns a 404 error.
        - `return jsonify(event)`: This line returns the event data in JSON format.

3. **Save the File**: Make sure to save your changes.

### Testing:

1. **Run Your Flask App**: If it's not already running, start your Flask application by running `python app.py` in your terminal.
2. **Open Postman**: Launch Postman or any API testing tool you're comfortable with.
3. **Create a GET Request**: In Postman, create a new GET request and set the URL to `http://localhost:8000/events/1` to fetch the event with ID 1.
4. **Send the Request**: Click the "Send" button.
5. **Check the Output**: You should see JSON data for the event with ID 1. If you see this, congrats! Your GET route works.
6. **Test Edge Cases**: Try fetching an event with an ID that doesn't exist (e.g., `http://localhost:8000/events/100`). You should get a 404 error with a message saying "Event not found."

---

## Part 2: Implement a POST Route to Add New Event

### Acceptance Criteria (AC):

1. Create a new POST route `/events`
2. The route should accept JSON data for a new event.
3. Update the hard-coded list with the new event's information.

### Steps:

1. **Import `request`**: At the top of your `app.py` file, import Flask's `request` object. This will allow us to access the incoming request data.

    ```python
    from flask import Flask, jsonify, request
    ```

2. **Add POST Route**: Below the `get_single_event()` function, let's add a new route for adding an event.

    ```python
    @app.route("/events", methods=["POST"])
    def add_event():
        new_event = request.json
        new_event['id'] = max([e['id'] for e in events]) + 1  # Assign a new ID
        events.append(new_event)
        return jsonify(new_event), 201
    ```
    - **Explanation**: 
        - `@app.route("/events", methods=["POST"])`: This line defines a new route that listens for POST requests.
        - `new_event = request.json`: This line extracts the JSON data from the incoming request.
        - `new_event['id'] = max([e['id'] for e in events]) + 1`: This line assigns a new ID to the event.
        - `events.append(new_event)`: This line adds the new event to our hard-coded list.
        - `return jsonify(new_event), 201`: This line returns the newly added event and a 201 status code, indicating successful creation.

3. **Save the File**: Don't forget to save your changes.

### Testing:

1. **Create a POST Request**: In Postman, create a new POST request and set the URL to `http://localhost:8000/events`.
2. **Set JSON Body**: Go to the "Body" tab in Postman, select "raw" and "JSON", and then enter the JSON data for a new event. For example:
    ```json
    {
        "name": "New Event",
        "description": "This is a new event",
        "startDate": "2023-10-01 19:00",
        "endDate": "2023-10-01 20:00",
        "location": "E281"
    }
    ```
![](https://github.com/Etown-Computer-Science-Club/csclub_website/blob/main/docs/postmanPostEx.png)
3. **Send the Request**: Click the "Send" button.
4. **Check the Output**: You should see the JSON data for the new event returned, along with a 201 status code, indicating that the event was successfully created.
5. **Verify Addition**: To confirm that the event was added, send a GET request to `http://localhost:8000/events` and check that the new event appears in the list.

---

## Refactoring

1. **Separate Data**: Move the hard-coded `events` list to a new Python file named `data.py`. Then, import this list into your `app.py` file.

    - **data.py**
        ```python
        events = [
            # Your events here
        ]
        ```
    - **app.py**
        ```python
        from data import events
        ```

2. **Use Flask's Blueprint**: To make our code more modular, we can use Flask's Blueprint feature. This allows us to group related routes together.

    - Create a new Python file named `events.py`.
    - Move the event-related routes (`get_events`, `get_single_event`, `add_event`) to this new file.
    - Use Blueprint to create a new 'events' blueprint and register the routes with it.

    - **events.py**
        ```python
        from flask import Blueprint, jsonify, request
        from data import events

        events_bp = Blueprint('events', __name__)

        @events_bp.route('/events', methods=['GET'])
        def get_events():
            # Your code here

        @events_bp.route('/events/<int:event_id>', methods=['GET'])
        def get_single_event(event_id):
            # Your code here

        @events_bp.route('/events', methods=['POST'])
        def add_event():
            # Your code here
        ```

    - **app.py**
        ```python
        from flask import Flask
        from events import events_bp

        app = Flask(__name__)
        app.register_blueprint(events_bp)

        if __name__ == '__main__':
            app.run(debug=True)
        ```

By following these refactoring guidelines, you'll make your code more organized and easier to manage as it grows.