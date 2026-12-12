- Configuration
	- .net framework config => using web.config
	- .net core config => using appsettings.json and a new config framework
	- launchSettings.json contains how the project should be launched
	- "Top-level statements” means the compiler generates the namespace,
	  class, and method elements for the main program in our application.
	- “Implicit using directives” mean the compiler automatically adds a
	  different set of using directives based on a project type, so we don’t have
	  to do that manually. These using directives are stored in the
	  obj/Debug/net6.0 folder of our project under the name
	  CompanyEmployees.GlobalUsings.g.cs:
	- ```c#
	  //progrm.cs for asp.net web api project
	  
	  
	  //create a webapplicationbuilder
	  var builder = WebApplication.CreateBuilder(args);
	  //builder is responsible for 4 things
	  // adding configuration using builder.Configuration
	  //registering services using builder.Services
	  //logging config with  builder.Logging
	  // Other IHostBuilder and IWebHostBuilder configuration
	  
	  //DI Container
	  builder.Services.AddControllers();
	  
	  
	  var app = builder.Build();
	  
	  // Configure the HTTP request pipeline. read below to understand
	  
	  app.UseHttpsRedirection();
	  
	  app.UseAuthorization();
	  
	  app.MapControllers();
	  
	  app.Run();
	  
	  ```
	- CORS (Cross-Origin Resource Sharing) is a mechanism to give or restrict 
	  access rights to applications from different domains.
	- app.UseSomething => to add a middleware pipeline
	- environment based settings :
		- While we develop our application, we use the “development” 
		  environment. But as soon as we publish our application, it goes to the 
		  “production” environment. Development and production environments 
		  should have different URLs, ports, connection strings, passwords, and 
		  other sensitive information.
		- net core handles environement using appsettings.{env}.json : ie appsettings.Developpment.json and appsettings.Production.json
		- The apsettings.{EnvironmentSuffix}.json files are used to override the 
		  main appsettings.json file. so it contains default values and then env specific are injected and replaced and the rest is left
		- To set which environment our application runs on, we need to set up the 
		  ASPNETCORE_ENVIRONMENT environment variable
		- launchsettings has a environmentVariables property thta can be set and VS will inject it into the project process when it runs whithout settings globaly OS wise , but in Prod env we usually set it OS wise
- Middleware
	- In the context of ASP.NET apps, middleware refers to components that are part of the request processing pipeline. Middleware sits between the web server and the application, and it plays a crucial role in handling requests and generating responses.
	- ASP.NET middleware components are responsible for processing incoming HTTP requests and performing various tasks such as authentication, logging, error handling, routing, and more. Each middleware component can inspect or modify the request or response before passing it along to the next component in the pipeline.
	- The ASP.NET Core middleware pipeline follows a specific order of execution, where each middleware component has an opportunity to handle the request and optionally invoke the next middleware in the pipeline. This allows for a modular and extensible architecture where different components can be added or removed to customize the request handling process.
	- Here's a simplified example of how middleware works in an ASP.NET Core app:
	  collapsed:: true
		- An HTTP request arrives at the web server (e.g., Kestrel).
		- The request is passed to the ASP.NET Core middleware pipeline.
		- The first middleware component in the pipeline receives the request and performs its designated task. For example, it might authenticate the user or log the request details.
		- If the middleware component needs to invoke the next middleware, it calls the `next` delegate.
		- The next middleware component in the pipeline receives the request, performs its task, and optionally invokes the next middleware.
		- This process continues until the request is processed by the final middleware component, which generates the HTTP response.
		- The response flows back through the middleware pipeline in reverse order, allowing each middleware component to inspect or modify it if necessary.
	- ![image.png](../assets/image_1685898202437_0.png)
	- piepeline flow
		- ![image.png](../assets/image_1763072550947_0.png)
		- we should register the exception handler in the early stage 
		  of the pipeline flow so it could catch all the exceptions that can happen in 
		  the later stages of the pipeline. When we create a new ASP.NET Core app, 
		  many of the middleware components are already registered in the order 
		  from the diagram. We have to pay attention when registering additional 
		  existing components or the custom ones to fit this recommendation.
		- To configure middle ware, we use the Run, Map, 
		  and Use extension methods on app
		- ```c#
		  //We use the Run method, which adds a terminal component to the app 
		  //pipeline. We can see we are not using the next delegate because 
		  //the Run method is always terminal and terminates the pipeline
		  // !!! Any Middleware Registered After Run will not be hit
		  app.Run(async context =>
		  {
		      await context.Response.WriteAsync("Hello World!");
		  });
		  ```
		- To chain multiple request delegates in our code, we can use 
		  the Use method. this method takes a func that takes two 
		  parameters, context and next:
		- ```c#
		  //before A
		  //Before B
		  //After B
		  //After A
		  
		  app.Use(async (context, next) =>
		  {
		     Console.WriteLine($"before A");
		     await next();
		     Console.WriteLine($"After A");
		  });
		  app.Use(async (context, next) =>
		  {
		      Console.WriteLine($"Before B");
		      await next.Invoke();
		      Console.WriteLine($"After B");
		  });
		  ```
		- The Map method is an extension method that accepts a path
		- even if there is NO `Run` inside the `Map` branch, the `Map` IS STILL TERMINAL for that request.
		- map creates a different timeline for middleware
		- this is why `MapControllers()` is always at the end?
		- ```C#
		  app.Use(async (context, next) => 
		  { 
		      Console.WriteLine($"Logic before executing the next delegate in the Use method"); 
		      await next.Invoke(); 
		      Console.WriteLine($"Logic after executing the next delegate in the Use method"); 
		  }); 
		  app.Map("/usingmapbranch", builder => 
		  { 
		      builder.Use(async (context, next) => 
		      { 
		          Console.WriteLine("Map branch logic in the Use method before the next 
		  delegate"); 
		          await next.Invoke(); 
		          Console.WriteLine("Map branch logic in the Use method after the next 
		  delegate"); 
		      }); 
		      builder.Run(async context => 
		      { 
		          Console.WriteLine($"Map branch response to the client in the Run method"); 
		          await context.Response.WriteAsync("Hello from the map branch."); 
		      }); 
		  }); 
		  app.Run(async context => 
		  { 
		      Console.WriteLine($"Writing the response to the client in the Run method"); 
		      await context.Response.WriteAsync("Hello from the middleware component."); 
		  }); 
		  ```
		- MapWhen does the same but it takes a predicate instead of path , predicate has access to context (request response etc ..)
		-
- Architecture :
	- Onion arch : Domain has abstraction , evetrything depends on Domain , apart presnetation which depends on Application (service or business logic called as well), nothinjg depends on infrasctructre (implementation):
	- Infrastructure → Domain  
	  Persistence → Domain  
	  Application → Domain  
	  Presentation → Application
	- All of the layers interact with each other strictly through the interfaces 
	  defined in the layers below. The flow of dependencies is towards the core 
	  of the Onion
	- Testability is very high with the Onion architecture because everything 
	  depends on abstractions. The abstractions can be easily mocked with a 
	  mocking library such as Moq.
	- The deeper the layer 
	  resides inside the Onion, the fewer dependencies it has.
- controllers
	- Controllers should only be responsible for handling requests, model
	  validation, and returning responses to the frontend or some HTTP client.
	  Keeping business logic away from controllers is a good way to keep them
	  lightweight, and our code more readable and maintainable
	- a web api controller extends ControllerBase with a APIController attribute on top of it, ControllerBase is an abstract class providing basic functionality for an mvc controller with no view 
	- Routing :
		- Convention-based routing 
		- Attribute based routing
	- naming resources :
		- The resource name in the URI should always be a noun and not an action. 
		  That means if we want to create a route to get all companies, we should 
		  create this route: api/companies and not this one:
		  /api/getCompanies.
		- Another important part we need to pay attention to is the hierarchy 
		  between our resources. In our example, we have a Company as a 
		  principal entity and an Employee as a dependent entity. When we create 
		  a route for a dependent entity, we should follow a slightly different 
		  convention: 
		  /api/principalResource/{principalId}/dependentResource,
		  Because our employees can’t exist without a company, the route for the 
		  employee's resource should be
		  /api/companies/{companyId}/employees.
	- A data transfer object (DTO) is an object that we use to transport data 
	  between the client and server application, we can use DTO to remove any 
	  property or concatenate properties into a single property. 
	  Moreover, there are situations where we want to map all the properties 
	  from a model class to the result — but still, we want to use DTO instead. 
	  The reason is if we change the database, we also have to change the 
	  properties in a model — but that doesn’t mean our clients want the result 
	  changed. So, by using DTO, the result will stay as it was before the model 
	  changes.to map between DTOs and Entities we use a mapper
	- Global Error handling :
		- The UseExceptionHandler middleware is a built-in middleware that we 
		  can use to handle exceptions
		- - It wraps the **rest of the pipeline** in a `try/catch`.
    
		- If **any downstream middleware / endpoint throws** an unhandled exception:
    
		    1. it **logs** it (via ASP.NET Core logging)
		        
		    2. it sets `HttpContext.Features` with the exception (`IExceptionHandlerFeature`)
		        
		    3. it **clears the current response** (if possible)
		        
		    4. it **re-executes the pipeline** on a special error endpoint (or runs your handler) to produce a clean response
		    5. you build an alternate mini piepeline inside it 
		- ```c#
		  public class ErrorDetails
		  {
		      public int StatusCode { get; set; }
		      public string? Message { get; set; }
		      public override string ToString() => JsonSerializer.Serialize(this);
		  }
		  
		  //extension method for porgram.cs
		  public static void ConfigureExceptionHandler(this WebApplication app,
		    ILoggerManager logger) {
		    app.UseExceptionHandler(appError => {
		      appError.Run(async context => {
		        context.Response.StatusCode = (int) HttpStatusCode.InternalServerError;
		        context.Response.ContentType = "application/json";
		        var contextFeature = context.Features.Get < IExceptionHandlerFeature > ();
		        if (contextFeature != null) {
		          logger.LogError($"Something went wrong: {contextFeature.Error}");
		          await context.Response.WriteAsync(new ErrorDetails() {
		            StatusCode = context.Response.StatusCode,
		              Message = "Internal Server Error.",
		          }.ToString());
		        }
		      });
		    });
		  }
		  //inside program.cs
		  var app = builder.build();
		  var logger = app.Services.GetRequiredService<ILoggerManager>();
		  app.ConfigureExceptionHandler(logger);
		  ```
		- this makes it possible to remove try catch blocks from our function
		- throw and handle custom exceptions :
			- in one of our services that returns a companyDTO by id, there is a possibility the company is null for the provided id, to deal with that we can use this
			- ```c#
			  //in  a exceptions folder , create this class
			  public abstract class NotFoundException: Exception {
			    protected NotFoundException(string message): base(message) {}
			  }
			  //for every not found case we inherit from the base class created above
			  public sealed class CompanyNotFoundException: NotFoundException {
			      public CompanyNotFoundException(Guid companyId): base($"The company with id: {companyId} doesn't exist in the 
			        database.
			        ") {}
			      }
			  
			      //inside the service 
			      public CompanyDto GetCompany(Guid id, bool trackChanges) {
			        var company = _repository.Company.GetCompany(id, trackChanges);
			        if (company is null)
			          throw new CompanyNotFoundException(id);
			        var companyDto = _mapper.Map < CompanyDto > (company);
			        return companyDto;
			      }
			      // modify exception middleware
			      public static class ExceptionMiddlewareExtensions {
			        public static void ConfigureExceptionHandler(this WebApplication app,
			          ILoggerManager logger) {
			          app.UseExceptionHandler(appError => {
			            appError.Run(async context => {
			              context.Response.ContentType = "application/json";
			              var contextFeature = context.Features.Get < IExceptionHandlerFeature > ();
			              if (contextFeature != null) {
			                context.Response.StatusCode = contextFeature.Error
			                switch {
			                  NotFoundException => StatusCodes.Status404NotFound,
			                    _ => StatusCodes.Status500InternalServerError
			                };
			                logger.LogError($"Something went wrong: {contextFeature.Error}");
			                await context.Response.WriteAsync(new ErrorDetails() {
			                  StatusCode = context.Response.StatusCode,
			                    Message = contextFeature.Error.Message,
			                }.ToString());
			              }
			            });
			          });
			        }
			      }
			     /*Additionally, you can see the advantage of using the base abstract 
			  exception class here (NotFoundException in this case). We are not 
			  checking for the specific class implementation but the base type. This 
			  allows us to have multiple not found classes that inherit from the 
			  NotFoundException class and this middleware will know that we want to 
			  return the NotFound response to the client.*/
			  ```
	- Parent/Child :
		- to retrieve child resource we include the parent id in the controller base path
		- ```c#
		  Route("api/companies/{companyId}/employees")]
		  [ApiController]
		  public class EmployeesController : ControllerBase
		  {...}
		  ```
  # Getting arguments from outside :
	- modern way Get 
		- ## 1) Route parameter (modern + REST-friendly)

```c#
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult GetById(int id) => Ok(new { id });
}
  ```
  Call: `GET /api/products/123`

	Notes:

- `{id:int}` is a **route constraint** → ensures it must be an int, otherwise it won’t match (typically 404).

	- Query string parameter
		- Call: `GET /api/products?id=123`
```c#
[HttpGet]
public IActionResult Get([FromQuery] int id) => Ok(new { id });
```
Notes:
		- With `[ApiController]`, `[FromQuery]` is often inferred, but I like it explicit when teaching/maintaining.
