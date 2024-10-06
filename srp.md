# 1. Introduction
Ever wondered why some parts of your codebase become a tangled mess as your project grows? The answer often lies in how responsibilities are divided across your classes.

This post will provide you with practical insights into identifying, breaking down and refactoring a class that is performing multiple tasks, by applying **Single Responsibility Principle** (**SRP** from here) to a real-world example. Let's start by looking at the project requirements that led to our initial approach.
# 2. Requirements
## 2.1. Expected Result
## 2.2. Technical Details
# 3. Development
## 3.1. Initial Approach
## 3.2. Initial Orchestrator Code
## 3.3. Problem with Initial Orchestrator
# 4. Refactor
## 4.1. Identifying Separate Responsibilities
## 4.2. Applying SRP
## 4.3. Refactored Orchestrator
# 5. Exercise
# 6. Conclusion
















# 1. Introduction
The **Single Responsibility Principle** (**SRP** from here) is key to writing clean and readable code. It ensures that each class or module has only one reason to change, making it easier to update, test, and debug code. And here is the official definition:
> _A class should have only one reason to change_.

The purpose of this post is to provide its readers with practical insights into identifying, breaking down and refactoring a class that is performing multiple tasks, by applying **Single Responsibility Principle** (**SRP** from here).The goal is to restructure a real-world class, so it performs only the specific task that aligns with its name and purpose.</br>

**NOTE:** For brevity I have omitted additional code such as
- initializing `HttpClient` and `OpenSearchClient`,
- further refactoring of specialized classes (if they are violating SRP).

# 2. Understanding the Requirement
Let's consider a class called: `InvoiceMatchOrchestrator` and as per the name, it is supposed to manage the invoice matching workflow logic. Now, you may ask, **what is invoice matching workflow logic?**
> _It is the order in which the invoice matching mechanism (fetching, matching, and saving of invoices) is executed_.

## 2.1. Expected result
Consider a developer is tasked with developing a service to perform matching of invoices, based on business logic, present in 2 different data sources (**PA** & **IA**). Then saving the matched invoices back to **PA**.

## 2.2. Technical details
- **PA's data source:** `PostgreSQL`, accessed via a Hasura GraphQL layer.
- **IA's data source:** `OpenSearch`.
- **Programming language:** `C#`.

## 2.3. Initial approach
Now, our developer only knows C# and .NET while rest other technologies are new to him and he needs to quickly develop the application for demo so, he takes an all-in-one approach during development. To implement the solution, he creates a class called: `InvoiceMatchOrchestrator` and this class handles the following tasks completely by itself:
- Fetching invoices from **PA** by creating and configuring an object of `HttpClient`.
- Fetching invoices from **IA** by creating and configuring an object of `OpenSearchClient`.
- The business logic to match the invoices (fetched in previous 2 points).
- Saving matched invoices in **PA**.

# 3. Resulting code
After initial development this is the resulting code (**RC** from here).
```
public class InvoiceMatchOrchestrator
{
  //This method's job is to orchestrate the invoice matching process
  public ICollection<Int32> ExecuteMatching(Int32 batchId)
  {
    //------ Fetch invoices from PA ------
    var query_FetchInvoices = "it contains hasura query to fetch invoices";
    var httpClient = new HttpClient();
    //configure httpClient and create the message request using batchId
    var response = httpClient.SendAsync(request);
    //check and parse the response
    var paInvoices = JsonSerializer.Deserialize<List<PaInvoice>>(stringifyJson);

    //------ Fetch invoices from IA ------
    var openSearchClient = new OpenSearchClient();
    //configure the openSearchClient and create search request using batchId
    var iaInvoices = openSearchClient.Search<List<IaInvoice>>(searchRequest);

    //------ Find matching invoices ------
    //logic to find the matching invoices

    //------ Save matching invoices ------
    var mutation_SaveMatches = "it contains hasura query to save invoices";
    //create the save request using matched invoices.
    var saveResponse = httpClient.SendAsync(saveRequest);
    //check and parse the response to generate the IDs of the saved result.
    return ids;
  }
}
```

# 4. Problem with Resulting Code

At this point the matching logic was not fully identified as it was an initial version developed for the demo, it quickly became complex, error prone, and less adaptable to new requirements, such as:
- The matched invoices should also be saved in **IA** (`OpenSearch`) along with **PA**.
- The invoice matching should be done on field/property `x` (abstracted for confidentiality) instead of `y`.

# 5. Identifying Separate Responsibilities
Although it is clear from the "Initial approach" section that the `InvoiceMatchOrchestrator` is handling 4 tasks by itself. But how to identify if a class is handling multiple responsibilities? By asking the following questions:
- What is the purpose of `InvoiceMatchOrchestrator` class? – Managing invoice matching workflow logic, i.e. coordinating tasks like fetching and matching invoices, and saving the matched invoices, without implementing those tasks itself.
- Shall I modify it when the change is NOT related to the workflow logic? – If yes, then `InvoiceMatchOrchestrator` is either performing multiple tasks or it is named incorrectly.
- The extra responsibilities identified in a class (`InvoiceMatchOrchestrator` in this case) that does not matches the class name should be delegated to specialized classes.

Now, keeping these 3 points in mind, let's revisit the code in **RC** and find the extra responsibilities that the orchestrator has taken up. Here is my find:
- Fetching invoices from **PA** itself, by creating an instance of `HttpClient` using `new` keyword.
- Fetching invoices from **IA** itself, by creating an instance of `OpenSearchClient` using `new` keyword.
- Performing the invoice matching logic itself.
- Saving the matched invoices in **PA** itself.

# 6. Refactoring by Applying SRP
Since the responsibilities have been identified, it is clear that we have to move them out of the orchestrator and into their respective classes. So, that the orchestrator can focus on managing the workflow logic and delegating everything else.
- First create a class `PaInvoiceService`, to interact with `PaInvoice` in **PA** via `HasuraClient`.
```
  //-------- Pa Invoice Service --------
  public interface IPaInvoiceService
  {
      Task<ICollection<PaInvoice>> GetInvoicesForBatchAsync(Int32 batchId);
  }

  public class PaInvoiceService : IPaInvoiceService
  {
      private const String GetInvoicesForBatchQuery = "hasura query";
      private readonly IHasuraClient _client;

      public PaInvoiceService(IHasuraClient client)
      {
          _client = client;
      }

      public async Task<ICollection<PaInvoice>> GetInvoicesForBatchAsync(Int32 batchId)
      {
          //create HasuraRequest object using GetInvoicesForBatchQuery+batchId
          var hasuraResponse = await _client.SendAsync(hasuraRequest);
          //validate and return invoices
          return hasuraResponse.Value;
      }
  }
```

- Create `HasuraClient` to establish communication between the application and Hasura server.
```
  //-------- Hasura Client --------
  public interface IHasuraClient
  {
      Task<HasuraResponse> SendAsync(HasuraRequest request);
  }

  public class HasuraClient : IHasuraClient
  {
      private readonly HttpClient _client;

      //See: https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory#typed-clients
      public HasuraClient(HttpClient client)
      {
          _client = client;
      }

      public async Task<HasuraResponse> SendAsync(HasuraRequest request)
      {
          //create HttpRequestMessage object from HasuraRequest
          var responseMessage = await _client.SendAsync(requestMessage)
          //check and parse to HasuraResponse and return
          return response;
      }
  }
```

- Create `IaInvoiceService` to fetch `IaInvoice` from **IA** via `OpenSearchClient`.
```
  //-------- Ia Invoice Service --------
  public interface IIaInvoiceService
  {
      Task<ICollection<IaInvoice>> GetInvoicesForBatchAsync(Int32 batchId);
  }

  public class IaInvoiceService : IIaInvoiceService
  {
      private readonly OpenSearchClient _client;

      public IaInvoiceService(OpenSearchClient client)
      {
          _client = client;
      }

      public async Task<ICollection<IaInvoice>> GetInvoicesForBatchAsync(Int32 batchId)
      {
          //create an object of OpenSearchRequest using batchId
          var openSearchResponse = await _client.SearchAsync(openSearchRequest);
          //check response, extract the invoices fetched, and return
          return openSearchResponse.Value;
      }
  }
```

- Create `InvoiceMatchProcessor` to perform the business logic — to generate a collection of matching invoices of type Invoice from a collection of `PaInvoice` and `IaInvoice`.
```
  //-------- Invoice Match Processor --------
  public interface IMatchProcessor
  {
      ICollection<Match> MatchInvoices(
          ICollection<PaInvoice> paInvoices,
          ICollection<IaInvoice> iaInvoices);
  }

  //------ Implementation ------
  public class InvoiceMatchProcessor : IMatchProcessor
  {
      public ICollection<Invoice> MatchInvoices(
          ICollection<PaInvoice> paInvoices,
          ICollection<IaInvoice> iaInvoices)
      {
          //the logic to match the invoices
          return matchedInvoices;
      }
  }
```

- Create `InvoiceService` to save a collection of objects of type `Invoice` in **PA**.
```
  //-------- Matched Invoice Service --------
  public interface IInvoiceService
  {
      Task<ICollection<Int32>> SaveMatchesAsync(ICollection<Invoice> matches);
  }

  public class InvoiceService : IInvoiceService
  {
      private const String SaveMatchedInvoiceMutation = "hasura-mutation";
      private readonly IHasuraClient _client;

      public InvoiceService(HasuraClient client)
      {
          _client = client;
      }

      public async Task<ICollection<Int32>> SaveMatchesAsync(ICollection<Invoice> matches)
      {
          //Use SaveMatchMutation + matches to create an object of HasuraRequest
          var response = _client.SendAsync(request);
          //extract collection of Ids of newly created matches from HasuraResponse
          return response.Value;
      }
  }
```

# 7. Resulting Orchestrator
After creating the specialized classes, we can now inject all the dependencies in the orchestrator that it needs to complete the work.
```
public class Orchestrator
{
    private readonly IPaInvoiceService _paInvoiceService;
    private readonly IIaInvoiceService _iaInvoiceService;
    private readonly IMatchProcessor _invoiceMatchProcessor;
    private readonly IMatchedInvoiceService _matchedInvoiceService;

    public Orchestrator(
        IPaInvoiceService paInvoiceService,
        IIaInvoiceService iaInvoiceService,
        IMatchProcessor invoiceMatchProcessor,
        IMatchedInvoiceService matchedInvoiceService)
    {
        _paInvoiceService = paInvoiceService;
        _iaInvoiceService = iaInvoiceService;
        _invoiceMatchProcessor = invoiceMatchProcessor;
        _matchedInvoiceService = matchedInvoiceService;
    }

    public async ICollection<Int32> ExecuteMatching(Int32 batchId)
    {
        //1. Fetch invoices from PA
        var paInvoices = await _paInvoiceService.GetInvoicesAsync(batchId);

        //2. Fetch invoices from IA
        var iaInvoices = await _iaInvoiceService.GetInvoicesAsync(batchId);

        //3. Perform invoice match
        var matchedInvoices = _invoiceMatchProcessor.MatchInvoices(paInvoices, iaInvoices);

        //4. Save the matched invoices
        var matchedInvoiceIds = await _matchedInvoiceService.SaveMatchesAsync(matchedInvoices);
        return matchedInvoiceIds;
    }
}
```

## 7.1. Exercise
Let's say a new requirement is introduced– the developer is now tasked with saving the matched invoices in **IA** (`OpenSearch`) as well. To incorporate this change:
- **Before refactoring –** The `InvoiceMatchOrchestrator` class will be modified, which will lead to more complexity, making the code harder to maintain, test, and understand.
- **After refactoring –** First, these matched invoices are a collection of type `Invoice` and `InvoiceService` is responsible for handling `Invoice` operations. So, to implement new requirement, we will first create a dedicated client/service – let's call it `MyApplicationNameOpenSearchClient` – responsible for actually saving data to `OpenSearch`. This client will then be injected into the `InvoiceService`, where the `SaveMatchAsync` method will call both `HasuraClient` and `MyApplicationNameOpenSearchClient` to save the matched invoices. Thus leaving the `InvoiceMatchOrchestrator` untouched.

The key point here is that only the class related to saving the matched invoices is modified, ensuring that changes are isolated to their specific classes while the overall workflow remains unchanged.

# 8. Conclusion
So, refactoring the orchestrator class by applying the SRP resulted in cleaner, readable, and testable design. By separating concerns – such as fetching invoices from PA and IA, performing the matching logic, and saving the matched invoices – each of these tasks are now handled by their respective classes. This approach allows the orchestrator to manage the workflow logic, while making future modifications easier and less risky.</br>

Since refactoring by applying SRP is an ongoing process, other classes withing the application, like `PaInvoiceService`, `IaInvoiceService`, etc, will be refactored as necessary, depending upon the frequency of changes and needs of the application.