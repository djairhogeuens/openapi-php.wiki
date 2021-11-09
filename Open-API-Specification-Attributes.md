# Open API Specification Attributes

In order to generate the OpenAPI documentation, `openapi-php` offers a set of attributes to declare and manipulate the output.
The core output is compliant with [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md).
A user is not required to be familiar with the full aspects of the OpenAPI Specification in order to use it, but as a reference it may answer a few questions regarding the generated output.

This page introduces the attributes provided by `openapi-php`. They are grouped into:

* [Quick Attribute Overview](#quick-attribute-overview)
* [OpenAPI](#openapi-attributes)
* [Operation](#operation-attributes)
* [Media](#media-attributes)
* [Security](#security-attributes)
* [Extensions](#extensions-attributes)
* [Other](#other-attributes)

The documentation for each attribute is meant as an overview of its usage.
Each attribute also has links to its PHP docs (both on the header and at the end of the overview).

**For your convenience, the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/index.html) and [petstore sample](https://github.com/djairhogeuens/openapi-php/tree/main/example) are available as well.**

At the very least:

`#[Path]` is required at class level to have OpenAPI scan root resources.

`#[<HTTP_METHOD>]` (e.g. `#[Get]`) is required at method level.

----

## Quick Attribute Overview

### OpenAPI

Name | Description
--- | ---
[`#[OpenAPIDefinition]`](#OpenAPIDefinition) | General metadata for an OpenAPI definition
[`#[Info]`](#info) | Info metadata for an OpenAPI definition
[`#[Contact]`](#contact) | Properties to describe the contact person for an OpenAPI definition
[`#[License]`](#license) | Properties to describe the license for an OpenAPI definition

### Operations

Name | Description
--- | ---
[`#[Operation]`](#operation) | Describes an operation or typically a HTTP method against a specific path.
[`#[Parameter]`](#parameter) | Represents a single parameter in an OpenAPI Operation.
[`#[RequestBody]`](#requestbody) | Represents the body of the request in an Operation
[`#[ApiResponse]`](#apiresponse) | Represents the response in an Operation
[`#[Tag]`](#tag) | Represents tags for an operation or for the OpenAPI definition.
[`#[Server]`](#server) | Represents servers for an operation or for the OpenAPI definition.
[`#[Callback]`](#callback) | Describes a set of requests
[`#[Link]`](#link) | Represents a possible design-time link for a response.

### Media

Name | Description
--- | ---
[`#[Schema]`](#schema) |  Allows the definition of input and output data.
[`#[ArraySchema]`](#arrayschema) |  Allows the definition of input and output data for array types.
[`#[Content]`](#content) | Provides schema and examples for a particular media type.

### Security

Name | Description
--- | ---
[`#[SecurityRequirement]`](#securityrequirement) | Lists the required security schemes to execute this operation.
[`#[SecurityScheme]`](#securityscheme) | Defines a security scheme that can be used by the operations.

### Extensions

Name | Description
--- | ---
[`#[Extension]`](#extension) | Adds an extension with contained properties
[`#[ExtensionProperty]`](#extensionproperty) | Adds custom properties to an extension

### Other

Name | Description
--- | ---
[`#[Hidden]`](#hidden) | Hides a resource, an operation or a property
[`#[ExternalDocumentation]`](#externaldocumentation) | Provides external documentation to a definition element

----

## OpenAPI Attributes

### [`#[OpenAPIDefinition]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-OpenAPIDefinition.html)

The `#[OpenAPIDefinition]` attribute may be used at class level to populate the definition-level fields of the OpenAPI document,
as in the example below.
It corresponds to the [OpenAPI](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#oasObject) object
in the specification, and allows to define info, tags, externalDocs, security requirements and servers.

See also related attributes sections below.

```php
    #[OpenAPIDefinition(
            info: new Info(
                    title: "the title",
                    version: "0.0",
                    description: "My API",
                    license: new License(name: "Apache 2.0", url: "http://foo.bar"),
                    contact: new Contact(url: "http://gigantic-server.com", name: "Fred", email: "Fred@gigagantic-server.com")
            ),
            tags: [
                    new Tag(name: "Tag 1", description: "desc 1", externalDocs: new ExternalDocumentation(description: "docs desc")),
                    new Tag(name: "Tag 2", description: "desc 2", externalDocs: new ExternalDocumentation(description: "docs desc 2")),
                    new Tag(name: "Tag 3")
            ],
            externalDocs: new ExternalDocumentation(description: "definition docs desc"),
            security: [
                    new SecurityRequirement(name: "req 1", scopes: ["a", "b"]),
                    new SecurityRequirement(name: "req 2", scopes: ["b", "c"])
            ],
            servers: [
                    new Server(
                            description: "server 1",
                            url: "http://foo",
                            variables: [
                                    new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"]),
                                    new ServerVariable(name: "var2", description: "var 2", defaultValue: "1", allowableValues: ["1", "2"])
                            ])
            ]
    )]
```

See the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-OpenAPIDefinition.html) for a complete list of supported properties.

### [`#[Info]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-Info.html)

The `#[Info]` attribute may be used in [`OpenAPIDefinition::$info`](#operation) to populate
the Info section of the OpenAPI document, as in the example below.
It corresponds to the [Info](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#infoObject) object
in the specification.

```php
#[OpenAPIDefinition(info:
    new Info(
              title: "the title",
              version: "0.0",
              description: "My API",
              license: new License(name: "Apache 2.0", url: "http://foo.bar"),
              contact: new Contact(url: "http://gigantic-server.com", name: "Fred", email: "Fred@gigagantic-server.com")
      )
)]
```
See the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-Info.html) for a complete list of supported properties.

### [`#[Contact]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-Contact.html)

The `#[Contact]` attribute adds contact properties to the `#[Info]` section of an OpenAPI definition - corresponding to the [Contact](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#contactObject) object in the specification, as in the example below:

```php
#[OpenAPIDefinition(info:
    new Info(
              title: "the title",
              version: "0.0",
              description: "My API",
              license: new License(name: "Apache 2.0", url: "http://foo.bar"),
              contact: new Contact(url: "http://gigantic-server.com", name: "Fred", email: "Fred@gigagantic-server.com")
      )
)]
```

See the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-Contact.html) for a list of supported properties.

### [`#[License]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-License.html)

The `#[License]` attribute adds license properties to the `#[Info]` section of an OpenAPI definition - corresponding to the [License](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#licenseObject) object in the specification. As in the example above:

```php
#[OpenAPIDefinition(info:
    new Info(
              title: "the title",
              version: "0.0",
              description: "My API",
              license: new License(name: "Apache 2.0", url: "http://foo.bar"),
              contact: new Contact(url: "http://gigantic-server.com", name: "Fred", email: "Fred@gigagantic-server.com")
      )
)]
```

See the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Info-License.html) for a list of supported properties.

----

## Operation Attributes

### [`#[Operation]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Operation.html)

The attribute may be used to define a resource method as an OpenAPI Operation, and/or to define additional properties for the Operation.

The following fields can also alternatively be defined at method level (as repeatable attributes in case of arrays),
in this case method level attributes take precedence over `Operation` attribute fields (see related section):

* tags: `#[Tag]`
* externalDocs: `#[ExternalDocumentation]`
* parameters: `#[Parameter]`
* responses: `#[ApiResponse]`
* requestBody: `#[RequestBody]`
* security: `#[SecurityRequirement]`
* servers: `#[Server]`
* extensions: `#[Extension]`
* hidden: `#[Hidden]`


Example 1: A really simple usage would be:

```php
    #[Get]
    #[Operation(summary: "Get users",
            description: "Get list of users")]
    public function getUsers(): Response {..}
```


Example 2: A sligthly extended example:
```php
    /**
     * @throws ApiException
     **/
    #[Get]
    #[Path("/{username}"]
    #[Operation(summary: "Get user by user name",
            responses: [
                    new ApiResponse(description: "The user",
                            content: new Content(mediaType: "application/json",
                                    schema: new Schema(implementation: User::class))),
                    new ApiResponse(responseCode: "400", description: "User not found")])]
    public function getUserByName(
            #[Parameter(description: "The name that needs to be fetched. Use user1 for testing.", required: true)] #[PathParam("username")] string $username): Response {
        $user = $userData->findUserByName($username);
        if (null !== $user) {
            return Response::ok()->entity($user)->build();
        } else {
            throw new NotFoundException(404, "User not found");
        }
    }
```

Example 3: Additional metadata defined:
```php

  #[Put]
  #[Consumes("application/json")]
  #[Operation(summary: "Update an existing pet",
          tags: ["pets"],
          security: new SecurityRequirement(
                                  name: "petstore-auth",
                                  scopes: "write:pets"),
          responses: [
                  new ApiResponse(
                     content: new Content(mediaType: "application/json",
                             schema: new Schema(implementation: Pet::class))),
                  new ApiResponse(responseCode: "400", description: "Invalid ID supplied"),
                  new ApiResponse(responseCode: "404", description: "Pet not found"),
                  new ApiResponse(responseCode: "405", description: "Validation exception") ]
    )]
    public function updatePet(
      #[RequestBody(description: "Pet object that needs to be added to the store", required: true,
                              content: #[Content(
                                      schema: #[Schema(implementation: Pet::class)])])] Pet $pet): Response {
        //..
    }
```

The `summary` of the attribute is a short description on the API. Since this is displayed in the list of operations in
Swagger-UI and the location is limited in size, this should be kept short (preferably shorter than 120 characters).
The `description` allows you to give significantly more details about the operations.

`responses` is a container for `ApiResponse` attributes, allowing to define possible responses which can include the
return type of the method along with other meta data. Notice that the actual method declaration returns a `Response` but
that is a general-purpose class and not the actual response sent to the user.

If the returned object is the actual result, it can be used directly instead of declaring it in the attribute.

In the examples above, the `#[Get]` or `#[Put]` attribute will be used as the (HTTP) `method` field of the operation,
and the `#[Path]` would tell us the path of the operation (operations are grouped under the same path, one for each HTTP method used).

Security related attribute is detailed in section [`#[SecurityRequirement]`](#securityrequirement) below.

The output for Example 2 would be:
```yaml
/user/{username}:
    get:
      summary: Get user by user name
      operationId: getUserByName
      parameters:
      - name: username
        in: path
        description: 'The name that needs to be fetched. Use user1 for testing. '
        required: true
        schema:
          type: string
      responses:
        default:
          description: The user
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        400:
          description: User not found
```

**For further details about this attribute, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Operation.html)
and usage examples in [PetstoreApi](https://github.com/djairhogeuens/openapi-php/tree/main/example/OpenApi/Example/PetstoreApi.php)**

### [`#[Parameter]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Parameter.html)

The attribute may be used on a method parameter to define it as a parameter for the operation, and/or to define additional
properties for the Parameter. It can also be used independently in  `Operation::$parameters` or at method level to add a
parameter to the operation, even if not bound to any method parameter.

In the OpenAPI Specification, this translates to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#parameterObject).

An example of usage:

```php
#[Path("/subscription/{subscriptionId}")]
public function getSubscription(
           #[Parameter(in: ParameterIn::PATH, name: "subscriptionId",
           			required: true, description: "parameter description",
           			allowEmptyValue: true, allowReserved: true,
           			schema: new Schema(
                                type: "string",
                                format: "uuid",
                                description: "the generated UUID"))] string $subscriptionId): Response { ... }
```

The output would be:

```yaml
/pet/{petId}:
    get:
      description: parameter description
      operationId: getSubscription
      parameters:
      - name: subscriptionId
        in: path
        description: the generated UUID
        required: true
        schema:
          type: string
          format: uuid
          description: the generated UUID
```

For further method parameters bound to the request body, see [RequestBody](#requestbody) below.


**For further details about this attribute, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Parameter.html).**

### [`#[RequestBody]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Parameters-RequestBody.html)

The attribute may be used on a method parameter to define it as the Request Body of the operation, and/or to define
additional properties for such request body. It maps to [OpenAPI spec RequestBody](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#requestBodyObject)

It can also be used at method level or as field of [`#[Operation]`](#operation), in which case it will not be bound to the specific parameter.

Also without a `#[RequestBody]` attribute at method parameter or method level or as a field of [`#[Operation]`](#operation), if a parameter is annotated with `#[Parameter]` with no `in` field specified, the parameter is resolved as a request body. This happens only when the HTTP method is associated with the `#[Put]` or `#[Post]` attribute. In case of multiple such parameters, only the first is considered.

```php
public function addPet(
        #[Parameter(description: "Pet object that needs to be added to the store", required: true)] Pet $pet): Response { ... }
```

The output would be:
```yaml
      requestBody:
        description: Pet object that needs to be added to the store
          content:
            application/json:
             schema:
              $ref: '#/components/schemas/Pet'
          required: true
```

We can add more meta data with the `#[RequestBody]` attribute:

```php
#[Post]
        #[Path("/user")]
        #[Operation(summary: "Create user",
                description: "This can only be done by the logged in user.")]
        public function methodWithRequestBodyAndTwoParameters(
                #[RequestBody(description: "Created user object", required: true,
                        content: new Content(
                                schema: new Schema(implementation: User::class)))] User $user,
                #[Parameter(in: ParameterIn::QUERY, name: "name",
           			schema: new Schema(
                                type: "string"))] ?string $name, #[Parameter(in: ParameterIn::QUERY, name: "code",
           			schema: new Schema(
                                type: "string"))] ?string $code): Response
                { ... }
```

The output would be:
```yaml
  post:
      summary: Create user
        description: This can only be done by the logged in user.
        operationId: methodWithRequestBodyAndTwoParameters
      parameters:
      - name: name
        in: query
        schema:
        type: string
      - name: code
        in: query
        schema:
        type: string
      requestBody:
        description: Created user object
        content:
        '*/*':
          schema:
            $ref: '#/components/schemas/User'
            required: true
      responses:
        default:
          description: no description
```

The `#[RequestBody]` might be affected by the `#[Consumes]` attribute: for every media type defined there will be an associated mediaType  in the RequestBody content.

```php
#[Post]
       #[Path("/pet")]
       #[Operation(summary: "Create pet",
               description: "Creating pet.")]
       #[Consumes(["application/json", "application/xml"])]
       public function methodWithTwoRequestBodyWithoutAttributeAndTwoConsumes(
               Pet $pet, User $user): Response { .. }
```

The output would be:
```yaml
post:
  summary: Create pet
  description: Creating pet.
  operationId: methodWithTwoRequestBodyWithoutAttributeAndTwoConsumes
  requestBody:
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Pet'
      application/xml:
        schema:
          $ref: '#/components/schemas/Pet'
  responses:
    default:
      description: no description
```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Parameters-RequestBody.html).**


### [`#[ApiResponse]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Responses-ApiResponse.html)

The attribute may be used at method level or as field of [`#[Operation]`](#operation) to define one or more responses of the Operation.
It maps to [OpenAPI spec ApiResponse](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#responseObject)

If no `#[ApiResponse]` is provided at method level or in the `#[Operation]` attribute, a default response will be generated,
inferring when possible the content/schema from the method return type.

A simple example of usage:

```php
    #[Delete]
    #[Path("/{username}")]
    #[Operation(summary: "Delete user",
            description: "This can only be done by the logged in user.")]
    #[ApiResponse(responseCode: "200", description: "user deteled")]
    #[ApiResponse(responseCode: "400", description: "Invalid username supplied")]
    #[ApiResponse(responseCode: "404", description: "User not found")]
    public function deleteUser(
            #[Parameter(in: ParameterIn::PATH, description: "The name that needs to be deleted", required: true] string $username): Response {...}
```

or


```php
    #[Delete]
    #[Path("/{username}")]
    #[Operation(summary: "Delete user",
            description: "This can only be done by the logged in user.",
            responses: [
                    new ApiResponse(responseCode: "200", description: "user deteled"),
                    new ApiResponse(responseCode: "400", description: "Invalid username supplied"),
                    new ApiResponse(responseCode: "404", description: "User not found")])]
    public function deleteUser(
            #[Parameter(in: ParameterIn::PATH, description: "The name that needs to be deleted", required: true)] string $username): Response {...}
```

In this case the response would be:

```yaml

    delete:
      summary: Delete user
      description: This can only be done by the logged in user.
      operationId: deleteUser
      parameters:
      - name: username
        in: path
        description: The name that needs to be deleted
        required: true
        schema:
          type: string
      responses:
        200:
          description: user deteled
        400:
          description: Invalid username supplied
        404:
          description: User not found
```

A more complex example, providing schema and examples:


```php
        #[Operation(
                summary: "Simple get operation",
                description: "Defines a simple get operation with no inputs and a complex",
                operationId: "getWithPayloadResponse",
                deprecated: true
        )]
        #[ApiResponse(
                responseCode: "200",
                description: "voila!",
                content: new Content(
                        mediaType: "application/json",
                        schema: new Schema(implementation: SampleResponseSchema::class)
                ))]
        #[ApiResponse(
                description: "boo",
                content: new Content(
                        mediaType: "*/*",
                        schema: new Schema(implementation: GenericError::class),
                        examples: [
                                new ExampleObject(name: "boo", value: "example",
                                        summary: "example of boo", externalValue: "example of external value")]
                        }

                )
        )]
        #[Path("/path")]
        #[Get]
        public function simpleGet(): void {
        }
```


```yaml

get:
      summary: Simple get operation
      description: Defines a simple get operation with no inputs and a complex
      operationId: getWithPayloadResponse
      responses:
        200:
          description: voila!
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SampleResponseSchema'
        default:
          description: boo
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/GenericError'
              examples:
                boo:
                  summary: example of boo
                  description: boo
                  value: example
                  externalValue: example of external value
      deprecated: true
```

An example with no `#[ApiRepsonse]` defined:

```php
    #[Get]
    #[Operation(description: "returns a value")]
    #[Path("/findAll")]
    public function getSimpleResponseWithParameters(...): SimpleResponse { ... }
```

In this case the response would be resolved from the return type:

```yaml

responses:
  default:
    description: no description
    content:
      '*/*':
        schema:
          $ref: '#/components/schemas/SimpleResponse'
```


The `#[Produces]` attribute can affect the contents of this attribute; `#[Produces]` response media types are added to the content
of operation responses:

```php
#[Produces(["application/json", "application/xml"])]
class UserResource {
  #[Get]
  #[Path("/login")]
  #[Operation(summary: "Logs user into the system",
          responses: [
                  new ApiResponse(description: "Successfully logged in",
                          content: new Content(schema: new Schema(type: "string"))),
                  new ApiResponse(responseCode: "400", description: "Invalid username/password supplied")])]
  public function loginUser( ... ): Response { ... }
}
```

In this case the result would be:

```yaml
/user/login:
  get:
    summary: Logs user into the system
    operationId: loginUser
    parameters:
    - name: username
      in: query
      description: The user name for login
      required: true
      schema:
        type: string
    - name: password
      in: query
      description: The password for login in clear text
      required: true
      schema:
        type: string
    responses:
      default:
        description: Successfully logged in
        content:
          application/json:
            schema:
              type: string
          application/xml:
            schema:
              type: string
      400:
        description: Invalid username/password supplied
```

**For further details about this attribute, usage and edge cases, check out the PHP docs [`#[ApiResponse]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Responses-ApiResponse.html).**

### [`#[Tag]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Tags-Tag.html)

The attribute may be applied at class or method level, or in [`Operation::$tags`](#operation) to define tags for the
single operation (when applied at method level) or for all operations of a class (when applied at class level).

When applied at method or class level, if only a name is provided, the tag will be added to operation only; if additional
fields are also defined, like `description` or `externalDocs`, the Tag will also be added to `openAPI.tags` field.

It maps to [OpenAPI spec Tag](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#tagObject)

A full example:

```php

#[OpenAPIDefinition(tags: [
        new Tag(name: "Definition First Tag"),
        new Tag(name: "Definition Second Tag full", description: "desc definition")
])]
#[Tag(name: "Second Tag")]
#[Tag(name: "Fourth Tag Full", description: "desc class", externalDocs: new ExternalDocumentation(description: "docs desc class"))]
#[Tag(name: "Fifth Tag Full", description: "desc class", externalDocs: new ExternalDocumentation(description: "docs desc class"))]
#[Tag(name: "Sixth Tag")]
class TagsResource {

    #[Get]
    #[Path("/")]
    #[Operation(tags: ["Example Tag", "Second Tag"])]
    #[Tag(name: "Third Tag")]
    #[Tag(name: "Second Tag")]
    #[Tag(name: "Fourth Tag Full", description: "desc", externalDocs: new ExternalDocumentation(description: "docs desc"))]
    public function getTags(): Response {
        return Response::ok()->entity("ok")->build();
    }
}

```

Resolves into:

```yaml

openapi: 3.0.2
tags:
- name: Definition First Tag
- name: Definition Second Tag full
  description: desc definition
- name: Fourth Tag Full
  description: desc
  externalDocs:
    description: docs desc
- name: Fifth Tag Full
  description: desc class
  externalDocs:
    description: docs desc class
paths:
  /:
    get:
      tags:
      - Third Tag
      - Second Tag
      - Fourth Tag Full
      - Example Tag
      - Fifth Tag Full
      - Sixth Tag
      operationId: getTags
      responses:
        default:
          description: default response


```

It can also be used in [`OpenAPIDefinition::$tags`](#openapidefinition) to define spec level tags:

```php
    #[OpenAPIDefinition(
            tags: [
                    new Tag(name: "Tag 1", description: "desc 1", externalDocs: new ExternalDocumentation(description: "docs desc")),
                    new Tag(name: "Tag 2", description: "desc 2", externalDocs: new ExternalDocumentation(description: "docs desc 2")),
                    new Tag(name: "Tag 3")
            ]
    )]
    class ClassWithAttribute {..}

```

```yaml
openapi: 3.0.2
tags:
- name: Tag 1
  description: desc 1
  externalDocs:
    description: docs desc
- name: Tag 2
  description: desc 2
  externalDocs:
    description: docs desc 2
- name: Tag 3

```

**For further details about this attribute, usage and edge cases, check out the PHP docs [`#[Tag]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Tags-Tag.html).**


### [`#[Server]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Servers-Server.html)

The attribute may be applied at class or method level, or in [`Operation::$servers`](#operation) to define servers for the
single operation (when applied at method level) or for all operations of a class (when applied at class level).

It maps to [OpenAPI spec Server](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#serverObject)

A full example:

```php

#[OpenAPIDefinition(
    servers: {
        new Server(
            description: "definition server 1",
            url: "http://definition1",
            variables: [
                new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"]),
                new ServerVariable(name: "var2", description: "var 2", defaultValue: "1", allowableValues: ["1", "2"])
            ])
    }
)]
#[Server(
        description: "class server 1",
        url: "http://class1",
        variables: [
                new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"]),
                new ServerVariable(name: "var2", description: "var 2", defaultValue: "1", allowableValues: ["1", "2"])
])]
#[Server(
        description: "class server 2",
        url: "http://class2",
        variables: [
                new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"])
])]
class ServersResource {

    #[Get]
    #[Path("/")]
    #[Operation(servers: {
            new Server(
                    description: "operation server 1",
                    url: "http://op1",
                    variables: [
                            new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"])
                    ])
    })]
    #[Server(
            description: "method server 1",
            url: "http://method1",
            variables: [
                    new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"])
    ])]
    #[Server(
            description: "method server 2",
            url: "http://method2"
    )]
    public function getServers(): Response {
        return Response::ok()->entity("ok")->build();
    }
}

```

Resolves into:

```yaml

openapi: 3.0.2
servers:
- url: http://definition1
  description: definition server 1
  variables:
    var1:
      description: var 1
      enum:
      - "1"
      - "2"
      default: "1"
    var2:
      description: var 2
      enum:
      - "1"
      - "2"
      default: "1"
paths:
  /:
    get:
      operationId: getServers
      responses:
        default:
          description: default response
      servers:
      - url: http://class1
        description: class server 1
        variables:
          var1:
            description: var 1
            enum:
            - "1"
            - "2"
            default: "1"
          var2:
            description: var 2
            enum:
            - "1"
            - "2"
            default: "1"
      - url: http://class2
        description: class server 2
        variables:
          var1:
            description: var 1
            enum:
            - "1"
            - "2"
            default: "1"
      - url: http://method1
        description: method server 1
        variables:
          var1:
            description: var 1
            enum:
            - "1"
            - "2"
            default: "1"
      - url: http://method2
        description: method server 2
        variables: {}
      - url: http://op1
        description: operation server 1
        variables:
          var1:
            description: var 1
            enum:
            - "1"
            - "2"
            default: "1"

```

It can also be used in [OpenAPIDefinition::$servers](#openapidefinition) to define spec level servers:

```php
    #[OpenAPIDefinition(
            servers: [
                    new Server(
                            description: "server 1",
                            url: "http://foo",
                            variables: [
                                    new ServerVariable(name: "var1", description: "var 1", defaultValue: "1", allowableValues: ["1", "2"]),
                                    new ServerVariable(name: "var2", description: "var 2", defaultValue: "1", allowableValues: ["1", "2"])
                            ])
            ]
    )]
    class ClassWithAttribute {..}


```

```yaml
openapi: 3.0.2
servers:
- url: http://foo
  description: server 1
  variables:
    var1:
      description: var 1
      enum:
      - "1"
      - "2"
      default: "1"
    var2:
      description: var 2
      enum:
      - "1"
      - "2"
      default: "1"

```

**For further details about this attribute, usage and edge cases, check out the PHP docs [`#[Server]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Servers-Server.html).**

### [`#[Callback]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Callbacks-Callback.html)

The attribute may be used at method level to add one ore more callbacks to the operation definition.

It maps to [OpenAPI spec Callback](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#callbackObject)

A usage example:

```php

    #[Path("/test")]
    #[Post]
    #[Callback(
            callbackUrlExpression: "http://$request.query.url",
            name: "subscription",
            operation: [
                    new Operation(
                            method: "post",
                            description: "payload data will be sent",
                            parameters: {
                                    new Parameter(in: ParameterIn::PATH, name: "subscriptionId", required: true, schema: new Schema(
                                            type: "string",
                                            format: "uuid",
                                            description: "the generated UUID",
                                            accessMode: AccessMode::READ_ONLY
                                    ))
                            },
                            responses: [
                                    new ApiResponse(
                                            responseCode: "200",
                                            description: "Return this code if the callback was received and processed successfully"
                                    ),
                                    new ApiResponse(
                                            responseCode: "205",
                                            description: "Return this code to unsubscribe from future data updates"
                                    ),
                                    new ApiResponse(
                                            responseCode: "default",
                                            description: "All other response codes will disable this callback subscription"
                                    )
                            ]),
                    new Operation(
                            method: "get",
                            description: "payload data will be received"
                    ),
                    new Operation(
                            method: "put",
                            description: "payload data will be sent"
                    )])]
    #[Operation(description: "subscribes a client to updates relevant to the requestor's account, as " .
            "identified by the input token.  The supplied url will be used as the delivery address for response payloads")]
    public function subscribe(#[Schema(required: true, description: "the authentication token " .
            "provided after initially authenticating to the application")] #[Parameter(in: ParameterIn::HEADER, name: "x-auth-token")] ?string $token,
                                          #[Schema(required: true, description: "the URL to call with response " .
                                                  "data")] #[Parameter(in: ParameterIn::QUERY, name: "url") ?string $url): SubscriptionResponse {
        return null;
    }

    class SubscriptionResponse {
        private ?string $subscriptionUuid;
    }

```

The output would be:

```yaml

callbacks:
  subscription:
    http://$request.query.url:
      post:
        description: payload data will be sent
        parameters:
        - name: subscriptionId
          in: path
          required: true
          schema:
            type: string
            description: the generated UUID
            format: uuid
            readOnly: true
        responses:
          200:
            description: Return this code if the callback was received and processed successfully
          205:
            description: Return this code to unsubscribe from future data updates
          default:
            description: All other response codes will disable

```

**For further details about this attribute, usage and edge cases, check out the PHP docs [`#[Callback]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Callbacks-Callback.html).**

### [`#[Link]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Links-Link.html)

The attribute may be applied in [ApiResponse::$links](#apiresponse) to add OpenAPI links to a response.

Please see [OpenAPI spec Link](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#linkObject) for futher details.

A usage example:

```php

class ClassWithOperationAndLinks {
        #[Path("/users")]
        #[Operation(operationId: "getUser",
                responses: [
                        new ApiResponse(description: "test description",
                                content: new Content(mediaType: "*/*", schema: new Schema(ref: "#/components/schemas/User")),
                                links: [
                                        new Link(
                                                name: "address",
                                                operationId: "getAddress",
                                                parameters: new LinkParameter(
                                                        name: "userId",
                                                        expression: "$request.query.userId"))
                ])]
        )]
        #[Get]
        public function getUser(#[Parameter(in: ParameterIn::QUERY)] ?string $userId): User {
            return null;
        }

        #[Path("/addresses")]
        #[Operation(operationId: "getAddress",

                responses: [
                        new ApiResponse(content: new Content(mediaType: "*/*",
                                schema: new Schema(ref: "#/components/schemas/Address")),
                                description: "test description")
        ])]
        #[Get]
        public function getAddress(#[Parameter(in: ParameterIn::QUERY)] ?string $userId): Address {
            return null;
        }
    }

```

The output would be:

```yaml

paths:
  /users:
    get:
      operationId: getUser
      parameters:
      - name: userId
        in: query
        schema:
          type: string
      responses:
        default:
          description: test description
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/User'
          links:
            address:
              operationId: getAddress
              parameters:
                userId: $request.query.userId
  /addresses:
    get:
      operationId: getAddress
      parameters:
      - name: userId
        in: query
        schema:
          type: string
      responses:
        default:
          description: test description
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/Address'

```

**For further details about this attribute, usage and edge cases, check out the PHP docs [`#[Link]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Links-Link.html).**

----

## Media Attributes

### [`#[Schema]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-Schema.html)


The attribute may be used to define a Schema for a set of elements of the OpenAPI spec, and/or to define additional
properties for the schema. It is applicable e.g. to parameters, schema classes (aka "models"), properties of such models,
request and response content, header.

The attribute may be used also to override partly (e.g. the name) or fully (e.g providing a completely different representation)
the schema of an element; for example if a specific class is provided as value of `Schema::$implementation` it will override
the element type.

The attribute [`#[ArraySchema]`](#arrayschema) shall be used for array elements; `ArraySchema` and `Schema` cannot coexist.

See also [OpenAPI spec Schema](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#schema) in the OpenAPI Specification.



`#[Schema]` can be used to annotate directly a model class:

```php
#[Schema(name: "DifferentModel", description: "Sample model for the documentation")]
class OriginalModel {...}
```

```yaml

 "DifferentModel": {
      "description": "Sample model for the documentation",
      .
      .
  }

```

And/Or a schema property:

```php
 #[Schema(description: "pet status in the store", allowableValues: ["available","pending","sold"])]
  public function getStatus(): string {
    return $status;
  }
```

And/Or in the `schema` field of `#[Parameter]`, `#[Header]` or `#[Content]` attributes

```php
#[ApiResponse(description: "Pets matching criteria",
                           content: new Content(schema: new Schema(implementation: Pet::class))
                   )]
```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-Schema.html).**

### [`#[ArraySchema]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-ArraySchema.html)

The attribute may be used to define a schema of type "array" for a set of elements of the OpenAPI spec, and/or to define additional
properties for the schema. It is applicable e.g. to parameters, schema classes (aka "models"), properties of such
models, request and response content, header.

The attribute may be used also to override partly (e.g. the name) or fully (e.g providing a completely different representation)
the schema of an element; for example if a specific class is provided as value of `Schema::$implementation` it will override
the element type.

The attribute [`#[Schema]`](#arrayschema) shall be used for non array elements; `ArraySchema` and `Schema` cannot coexist.

See also [OpenAPI spec Schema](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#schema) in the OpenAPI Specification.

An example applied to a response:

```php

    /**
     * @return User[]
     */
    #[Operation(
            summary: "Get a list of users",
            description: "Get a list of users registered in the system",
            responses: [new ApiResponse(
                    responseCode: "200",
                    description: "The response for the user request",
                    content: [
                            new Content(
                                    mediaType: "application/json",
                                    array: new ArraySchema(schema: new Schema(implementation: User::class))
                            )
                    ])
            ]
    )]
    #[Get]
    #[SecurityRequirement(name: "JWT")]
    #[Path("/user")]
    public function getUsers(): array {
        return null;
    }

    class User {
        public string $foo;
    }

```

with output:

```yaml

openapi: 3.0.2
paths:
  /user:
    get:
      summary: Get a list of users
      description: Get a list of users registered in the system
      operationId: getUsers
      responses:
        200:
          description: The response for the user request
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
      security:
      - JWT: []
components:
  schemas:
    User:
      type: object
      properties:
        foo:
          type: string

```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-ArraySchema.html).**


### [`#[Content]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-Content.html)


The attribute may be used to define the content/media type  of a parameter, request or response, by definining it as field
of `#[Parameter]`, `#[RequestBody]` and `#[ApiResponse]` attributes, and matches related OpenAPI specification `content` property
of `Parameter Object`, `Request Body Object` and `Response Object`.

See also [OpenAPI spec Media Type](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#mediaTypeObject) in the OpenAPI Specification.

```php
#[ApiResponse(
    content: new Content(mediaType: "application/json",
            schema: new Schema(implementation: Pet::class)))]
```

```yaml

responses:
  default:
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Pet'
  400:
    description: Invalid status value

```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Media-Content.html).**

----

## Security Attributes

###  [`#[SecurityScheme]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Security-SecurityScheme.html)

The attribute may be used at class level (also on multiple classes) to add securitySchemes to spec components section.

See also [OpenAPI spec Security Scheme](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#securitySchemeObject) in the OpenAPI Specification.


An example:

```php
#[SecurityScheme(name: "myOauth2Security",
           type: "oauth2",
           flows: new OAuthFlows(
                   implicit: new OAuthFlow(authorizationUrl: "http://url.com/auth",
                           scopes: [new OAuthScope(name: "write:pets", description: "modify pets in your account")])))]
   class OAuth2SchemeOnClass { ... }
```

The output would be:

```yaml

components:
  securitySchemes:
    myOauth2Security:
      type: oauth2
      flows:
        implicit:
          authorizationUrl: http://url.com/auth
          scopes:
            name: write:pets
            description: modify pets in your account

```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Security-SecurityScheme.html).**


###  [`#[SecurityRequirement]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Security-SecurityRequirement.html)

The attribute may be applied at class or method level, or in [Operation::$security](#operation) to define security requirements
for the single operation (when applied at method level) or for all operations of a class (when applied at class level).

It can also be used in [OpenAPIDefinition::$security](#openapidefinition) to define spec level security.

See also [OpenAPI spec Security Requirement](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#securityRequirementObject) in the OpenAPI Specification.


An example:

```php
#[SecurityScheme(name: "myOauth2Security",
        type: "oauth2",
        flows: new OAuthFlows(
                implicit: new OAuthFlow(authorizationUrl: "http://url.com/auth",
                        scopes: [new OAuthScope(name: "write:pets", description: "modify pets in your account")])))]
class SecurityRequirementOnClass {
    #[Operation(description: "operation")]
    #[SecurityRequirement(name: "myOauth2Security", scopes: "write: read")]
    #[Get]
    #[Path("/")]
    public function getResponse(): Response {
        return null;
    }
}
```

The output would be:

```yaml

openapi: 3.0.2
paths:
  /:
    get:
      description: operation
      operationId: getResponse
      responses:
        default:
          description: no description
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/Response'
      security:
      - myOauth2Security:
        - 'write: read'
components:
  schemas:
    Response:
      type: object
      properties:
        context:
          type: object
          additionalProperties: {}
        cancelled:
          type: boolean
        done:
          type: boolean
  securitySchemes:
    myOauth2Security:
      type: oauth2
      flows:
        implicit:
          authorizationUrl: http://url.com/auth
          scopes:
            name: write:pets
            description: modify pets in your account

```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Security-SecurityRequirement.html).**

----

## Extensions Attributes

### [`#[Extension]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Extensions-Extension.html)

The extension attribute allows adding  [vendor extensions](https://github.com/OAI/OpenAPI-Specification/blob/3.0.2/versions/3.0.2.md#specificationExtensions) to an OpenAPI definition.

### [`#[ExtensionProperty]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Extensions-ExtensionProperty.html)

An individual property within an extension - see previous [`#[Extension]`](#extension) section for examples.

Note that `#[ExtensionProperty]` boolean field `parseValue`, when set to `true`, allows to have the extension value parsed and serialized as JSON/YAML:

```php
#[Operation(extensions: {
    new Extension(properties: [
            new ExtensionProperty(name: "codes", value: "[\"11\", \"12\"]", parseValue: true),
            new ExtensionProperty(name: "name", value: "Josh")])
})]
public function getSummaryAndDescription(): Response {...}
```

will be resolved into:

```yaml
x-name: "Josh"
x-codes:
- "11"
- "12"
```


----

## Other Attributes

###  [`#[Hidden]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Hidden.html)

Marks a given resource, class or bean type as hidden, skipping while reading / resolving.

An example:

```php

    #[Path("/user")]
    #[Produces(["application/json", "application/xml"])]
    class HiddenAnnotatedUserResourceMethodAndData {
        private UserData $userData = new UserData();

        #[Post]
        #[Hidden]
        #[Operation(summary: "Create user",
                description: "This can only be done by the logged in user.")]
        #[Path("/1")]
        public function createUser(
                #[Parameter(description: "Created user object", required: true)] User $user): Response {
            $this->userData->addUser($user);
            return Response::ok()->entity("")->build();
        }

        #[Post]
        #[Operation(summary: "Create user",
                description: "This can only be done by the logged in user.")]
        #[Path("/2")]
        public function createUserWithHiddenBeanProperty(
                #[Parameter(description: "Created user object", required: true)] UserResource $user): Response {
            return Response::ok()->entity("")->build();
        }
    }


```

The output would be:

```yaml

openapi: 3.0.2
paths:
  /user/2:
    post:
      summary: Create user
      description: This can only be done by the logged in user.
      operationId: createUserWithHiddenBeanProperty
      requestBody:
        description: Created user object
        content:
          '*/*':
            schema:
              $ref: '#/components/schemas/UserResourceBean'
        required: true
      responses:
        default:
          description: default response
components:
  schemas:
    UserResourceBean:
      type: object
      properties:
        foo:
          type: string


```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-Hidden.html).**

###  [`#[ExternalDocumentation]`](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-ExternalDocumentation.html)

The attribute may be used at method level or as field of [Operation::$externalDocs](#operation) to add a reference to an external resource for
extended documentation of an `Operation`.

It may also be used to add external documentation to `Tag`, `Header` or `Schema`, or as field of [OpenAPIDefinition::$externalDocs](#openapidefinition).

An example:

```php

    #[Path("/user")]
    #[Produces(["application/json", "application/xml"])]
    class HiddenAnnotatedUserResourceMethodAndData {
        private UserData $userData = new UserData();

        #[Post]
        #[Hidden]
        #[Operation(summary: "Create user",
                description: "This can only be done by the logged in user.")]
        #[Path("/1")]
        public function createUser(
                #[Parameter(description: "Created user object", required: true)] User user): Response {
            $this->userData->addUser($user);
            return Response::ok()->entity("")->build();
        }

        #[Post]
        #[Operation(summary: "Create user",
                description: "This can only be done by the logged in user.")]
        #[Path("/2")]
        public function createUserWithHiddenBeanProperty(
                #[Parameter(description: "Created user object", required: true)] UserResource $user): Response {
            return Response::ok()->entity("")->build();
        }
    }


```

The output would be:

```yaml

openapi: 3.0.2
paths:
  /user/2:
    post:
      summary: Create user
      description: This can only be done by the logged in user.
      operationId: createUserWithHiddenBeanProperty
      requestBody:
        description: Created user object
        content:
          '*/*':
            schema:
              $ref: '#/components/schemas/UserResourceBean'
        required: true
      responses:
        default:
          description: default response
components:
  schemas:
    UserResourceBean:
      type: object
      properties:
        foo:
          type: string


```

**For further details about this attribute, usage and edge cases, check out the [PHP docs](https://djairhogeuens.github.io/openapi-php/docs/classes/OpenApi-Attributes-ExternalDocumentation.html).**
