### An API endpoint that implements the url ending with /providers http://52.168.16.136/app/api/provider/getprovider/?state=CA&max_discharges=125

### Above mentioned API is to meet the deliverable requirement, else system under the hood is using different API with authorization. Thus http://52.168.16.136/app/api/provider/?state=CA&max_discharges=125 will result in {"Message":"Authorization has been denied for this request."}

### URI of Application http://52.168.16.136/UI/ Use credential **test/test** to login.

### Project Structure

* Provider.UI - Front end layer
* Provider - Application layer
* Provider.Test - Application layer unit tests
* Hosting - Azure
* Stack

### Front end: 
* Angular 4, used angular-cli for scaffolding.
* Application Layer: Web Api
* Testing: MS Test
* Dependency Injector: StructureMap
* Mocking: Moq.
* Database: Sql Server

Angular offers a very clean way to create modular code. 
* Option to use JS in OO or FS (RxJx)
* Its backed by power full scaffolding tool
* Use of Typescript adds the benefit of type safety

### Assumptions:
* No Cache layer
* Basic Exception handling
* No Validations for input field. If no filter is provided system will fetch all the Providers.
* Dapper micro ORM

### Implementation:
* Preferred a value picker over a text field for states (ideally should have been in a separate service driven out of cache)
* Bonus:Provided option to specify the fields user want to see in result.
* Proving nothing in filter fields will fetch all Providers
* Added client side paging.
* Bonus:Token based authentication, works with credential test/test.

IDE UI : VS Code IDE Application layer: VS 17 Both projects are decoupled in sense that Provider.UI is not part of Project.sln file.