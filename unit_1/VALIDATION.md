Validating Request Data

Methods of Validation
- client side validation -> check required fields before sending HTTP requests
- server side validation -> check on backend (higher level of security & accuracy but introduces delay)
- combined validation

Enabling Validation Functionality
dependcies {
    // Other dependencies..
    implementation 'org.springframework.boot:spring-boot-starter-validation'
}

A Simple POJO
public class TodoItem {

    @NotBlank(message = "Title is mandatory")
    @Size(min = 3, message = "Title must be at least 3 characters")
    private String title;

    private boolean completed;

    // Getters and Setters
    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public boolean isCompleted() {
        return completed;
    }

    public void setCompleted(boolean completed) {
        this.completed = completed;
    }
}

Adding Validation to the Endpoint
@RestController
public class TodoController {

    private final TodoRepository todoRepository;

    public TodoController(TodoRepository todoRepository) {
        this.todoRepository = todoRepository;
    }

    @PostMapping("/todo")
    public String addTodo(@Valid @RequestBody TodoItem todoItem) { // @Valid ensures the req body is validated according to rules in POJO
        // Assuming todoRepository is correctly set up with proper configuration
        todoRepository.save(todoItem);
        return "Todo added!";
    }
}

Useful Annotations
There are several other useful annotations provided by the jakarta.validation.constraints package. Here are a few:
    - @Min(value): Ensures that a numeric field is greater than or equal to the specified value.
    - @Max(value): Ensures that a numeric field is less than or equal to the specified value.
    - @Email: Validates that a string is a well-formed email address.
    - @Pattern(regexp): Validates that a string matches the specified regular expression.
    - @Future: Ensures that a date field is in the future.
    - @Past: Ensures that a date field is in the past.
