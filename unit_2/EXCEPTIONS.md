Exception Handling in Spring Boot

Understanding Error Handling in Spring Boot
- @ExceptionHandler -> controller-level exception handling
- @ControllerAdvice -> global exception handling
- ResponseStatusException -> endpoint specific exception handling

The Controller-Level @ExceptionHandler
- may lead to redundancy across controllers
@RestController
public class TodoController {

    @GetMapping("/todos/{id}")
    public Todo getTodoById(@PathVariable Long id) {
        // Assume findTodoById(id) throws IllegalArgumentException if id is invalid
        return findTodoById(id);
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgumentException(IllegalArgumentException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }
}

Global Exception Handling with @ControllerAdvice
- less straight forward to track
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgumentException(IllegalArgumentException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(TodoNotFoundException.class)
    public ResponseEntity<String> handleTodoNotFoundException(TodoNotFoundException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
    }
}


Using ResponseStatusException
- simple & direct but not as flexible or reusable (requires explicit handling)
@RestController
@RequestMapping("/todos")
public class TodoController {

    @GetMapping("/{id}")
    public Todo getTodoById(@PathVariable Long id) {
        Todo todo = findTodoById(id);
        if (todo == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Todo not found");
        }
        return todo;
    }
}

server.error.include-message Property
- by default Spring does not include error messages to reduce the risk of exposing sensitive info
{
    "timestamp": "2024-08-10T12:00:00.000+00:00",
    "status": 404,
    "error": "Not Found",
    "path": "/todos/invalid-id"
}
- To control whether the "message" field is included in error responses, you should set the server.error.include-message property in the application.properties file. This property supports three values:
    - always – The "message" field is always included in error responses.
    - never – The "message" field is never included in error responses.
    - on_param – The "message" field is included in error responses only if the request contains the parameter message=true. Otherwise, the - response won't include the "message".


Rule of Thumb
- If an exception is specific to a method, use ResponseStatusException. This allows you to throw HTTP status exceptions directly from your code for straightforward case handling.
- If an exception is specific to a controller, use @ExceptionHandler at the controller level. This approach is quick and easy for handling exceptions localized to a single controller.
- If an exception can happen across multiple controllers, use @ControllerAdvice. This provides a centralized, reusable way to handle exceptions globally across all controllers.