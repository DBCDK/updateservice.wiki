Web service for validating and committing bibliographic records to the original DB which is part of the Open Search data well complex.

### Versions

| Version | Endpoint                                        | Environment | WSDL                                                 |
|---------|-------------------------------------------------|-------------|------------------------------------------------------|
| 2.0     | https://update.addi.dk/UpdateService/2.0        | production  | https://update.addi.dk/UpdateService/2.0?wsdl        |
| 2.0     | https://updatestaging.addi.dk/UpdateService/2.0 | staging     | https://updatestaging.addi.dk/UpdateService/2.0?wsdl |
| 2.0     | http://oss-services.dbc.dk/UpdateService/2.0    | test        | http://oss-services.dbc.dk/UpdateService/2.0?wsdl    |

### Authentication

The service requester must be identified using their netpunkt-login. The purpose of the authentication is to ensure that a record can only be updated on behalf of the library that the record belongs to.

### Template/schema documentation

http://www.danbib.dk/fbs#skabelon (in Danish)

### Service operations

The service has two operations: updateRecord and getSchemas.
updateRecord can be used to commit a record to the repository. The record is validated against the schema specified with the parameter schemaName. A schema represents a specific type of material (eg. book, movie, audio book). Available schema names can be retrieved using the getSchemas-operation.
If the parameter option is set to validate_only, the record is validated but not actually committed to the repository. 
updateRecord-parameters:

<< Lots of tables >>

### Request examples
#### getSchema request:

` <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:cat="http://oss.dbc.dk/ns/catalogingUpdate">`
    `<soapenv:Header/>`
    `<soapenv:Body>`
       `<cat:getSchemas>`
          `<cat:getSchemasRequest>`
             `<cat:authentication>`
                `<cat:groupIdAut>...</cat:groupIdAut>`
                `<cat:passwordAut>...</cat:passwordAut>`
                `<cat:userIdAut>...</cat:userIdAut>`
             `</cat:authentication>`
          `</cat:getSchemasRequest>`
       `</cat:getSchemas>`
    `</soapenv:Body>`
 `</soapenv:Envelope>`