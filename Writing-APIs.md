1. Write the function that will be responsible for the endpoint logic.
```python
def my_endpoint():
    pass
```

2. Add a decorator to the function
Add a route decorator from the `Blueprint` object
```python
blueprint = Blueprint(...)

@blueprint.route('/my_endpoint')
def my_endpoint():
    pass
```
