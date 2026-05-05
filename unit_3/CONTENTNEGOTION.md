Content Negotiation in Spring Boot

Understanding Content Negotion
- crucial for supporting multiple resonse formats from a single endpoint
- makes our APIs more flexible and accommodating for different client requirements


Adding Necessary Dependencies
implementation 'com.fasterxml.jackson.dataformat:jackson-dataformat-xml'
- includes necessaryh components for serializing and deserialzing XML data using Jackson
implementation 'jakarta.xml.bind:jakarta.xml.bind-api:3.0.1'
- provides the Jakarta XML Binding API, which is used for converting Java objects to XML and vice versa


Changes on the Controller
- produces attribute tells Spring Boot which media trypes this endpoint can return
@GetMapping(value = "/{id}", produces = { MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE })
public TodoItem getTodoItemById(@PathVariable int id) {
    return todoItemRepository.findById(id).orElseThrow(() -> new NoSuchElementException("Todo item with id " + id + " not found"));
}


Content Negotion Strategies
- URL Parameter Strategy -> 
    - GET /todo/123?format=xml to request XML data 
    - GET /todo/123?format=json to request JSON data.
- Accept Header Strategy -> 
    - GET /todo/123 with Accept: application/xml in the request header to request XML data
    - GET /todo/123 with Accept: application/json in the request header to request JSON data.


The URL Parameter Strategy
@Configuration
public class ContentNegotiationConfig implements WebMvcConfigurer {

    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(true) // Enable content negotiation via URL parameter
            .parameterName("format") // Specify the parameter name to look for in the URL
            .defaultContentType(MediaType.APPLICATION_JSON) // Set the default content type
            .mediaType("json", MediaType.APPLICATION_JSON) // Map "json" to MediaType.APPLICATION_JSON
            .mediaType("xml", MediaType.APPLICATION_XML); // Map "xml" to MediaType.APPLICATION_XML
    }
}


The Accept Header Strategy
@Configuration
public class ContentNegotiationConfig implements WebMvcConfigurer {

    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(false) // Disable content negotiation via URL parameter
            .ignoreAcceptHeader(false) // Enable content negotiation via Accept header
            .defaultContentType(MediaType.APPLICATION_JSON) // Set default content type
            .mediaType("json", MediaType.APPLICATION_JSON) // Map "json" to MediaType.APPLICATION_JSON
            .mediaType("xml", MediaType.APPLICATION_XML); // Map "xml" to MediaType.APPLICATION_XML
    }
}