# Swagger API-Dokumentation

Wie bereits im [fachlichen](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/API_Fachlich#swagger-konfiguration) 
Teil erwähnt, haben wir während der Entwicklung das Tool "Swagger" verwendet, welches die Endpunkte 
der API automatisch dokumentiert. Hierdurch wird der allgemeine Aufwand der API-Dokumentation verringert. Für die Verwendung
des Tools werden keine bzw. nur sehr wenige Kenntnisse vorausgesetzt.

## Aufbau Swagger-Dokumentation

### Config-Klasse:
Für die erfolgreiche Integration wird ein Startpunkt als Ausgangslage für die Verwendung von Swagger benötigt. Dieser 
Startpunkt wird mit der config-Klasse "SwaggerConfig" beschrieben.
```
@Configuration
@EnableSwagger2
public class SwaggerConfig {

//    API DOKU unter folgendem Link: http://localhost:8080/swagger-ui.html
    @Bean
    public Docket productApi() {
        return new Docket(DocumentationType.SWAGGER_2)
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.KaufLokal.KaufLokalApplication"))
                .build()
                .apiInfo(getAPIMetaData());
    }

    // API meta-data information
    private ApiInfo getAPIMetaData() {
        return new ApiInfo("KaufLokalApplication", "The backend of the KaufLokalApplication","1.0",
                "",
                new Contact(
                        "Prof. Dr. Dietlind Zühlke",
                        "https://www.th-koeln.de/personen/dietlind.zuehlke/",
                        "dietlind.zuehlke@th-koeln.de"),
                        "https://www.th-koeln.de/personen/dietlind.zuehlke/",
                        "https://www.th-koeln.de/personen/dietlind.zuehlke/");
    }
}
```
## Rest-Controller-Dokumentation
Die folgenden Abschnitte verdeutlichen die Funktionsweise der Swagger-Dokumentation.
### @API:
```
@Api(description = "API-endpoint ExampleRestController!")
public interface ExampleRestController{

// code...
   
}
oder

@Api(description = "API-endpoint ExampleRestController!")
public class ExampleRestController{

// code...
   
}

```
### @ApiOperation
```
@GetMapping("/Exaple")
@ApiOperation(value = "This method returns a list of all Example")
public List<Example> getExampleList();

```

### @ApiResponses
```
@ApiResponses(value = {@ApiResponse(code = 100, message = "100 is the MSG"),
            @ApiResponse(code = 123, message = "123 is the MSG"),
            @ApiResponse(code = 300, message = "300 is the MSG")})
    @GetMapping
    public String getExample(){
        return null;
    }

```

### @ApiModelProperty and @ApiModel
```

@ApiModel (
    value       = "Example class",
    description = "This is a sample entity from the Api package."
)
@Entity(name = "Example Table")
publi class Example {
@ApiModelProperty(
  value = "An Example",
  name = "exampleObj",
  dataType = "String",
  example = "Gustav Grün")
String exampleObj;

}
```

### @ApiParam
```
@PostRequest("/xyz")
public Example createExample(
  @ApiParam(
    name =  "example",
    type = "String",
    value = "create an example",
    example = "Gustav Grün",
    required = true)
  @RequestParam String example) {
 
    Example example = new Example(example);
    return example;
}

```
