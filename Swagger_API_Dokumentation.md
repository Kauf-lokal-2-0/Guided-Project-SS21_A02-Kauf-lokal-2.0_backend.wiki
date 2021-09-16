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

## Swagger-UI
Die folgenden Kapitel beschreiben exemplarisch den Aufbau der Swagger-UI und deren Funktionsweise.
### Swagger Übersicht
In dieser Abbildung erkennt man die Auflistung der verschiedenen Controller. Zudem werden hier auch die verschiedenen Informationen 
der Initial-Datei aufgelistet (Created by.., See more at... usw.).

![Swagger-Übersicht](images/swagger_uebersicht.PNG "Swagger-Übersicht")
### Swagger-Detail-Übersicht
Mit einem Klick auf die einzelnen Controller öffnet sich eine entsprechende Detail-Ansicht. Hier werden die verschiedenen 
API-Mapping-Operationen aufgelistet, welche ebenfalls mit einem Klick eingesehen werden können (nächstes Bild).

![Swagger-Übersicht-Details](images/swagger_uebersicht_details.PNG "Swagger-Übersicht-Details")
### Swagger-Beispiel < Get >
Über einen Klick auf eine entsprechende Operation, werden hier die zugehörigen Details zu dieser Operation angezeigt. Zudem 
befindet sich hier ein zusätzlicher Knopf "Try it out!", wodurch die entsprechenden Ergebnisse eingesehen werden können (nächstes Bild).

![Swagger-Übersicht-Details-Get](images/swagger_uebersicht_details_get.PNG "Swagger-Übersicht-Details-Get")
### Beispiel-Ausführung < Get >
Über den Knopf "Try it out!" können die entsprechenden Ergebnisse dieser API-Mapping-Operation eingesehen werden. In diesem Beispiel 
wurde die GET Operation ausgeführt, alle Vendors werden ausgegeben.

![Swagger-Übersicht-Details-Get-Executed](images/swagger_uebersicht_details_get_executed.PNG "Swagger-Übersicht-Details-Get-Executed")


