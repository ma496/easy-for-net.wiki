## Endpoints Commands

### CRUD Endpoint Command

**Command:** `dotnet efn crudendpoint` or `dotnet efn crud`

**Description:** Create CRUD endpoints (Create, Read, Update, Delete, List) for an entity.

**Options:**
- `--name` or `-n`: Name of the class for CRUD operations. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoints. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)

### Create Endpoint Command

**Command:** `dotnet efn createendpoint` or `dotnet efn cep`

**Description:** Create an endpoint with request, response, validator, and mapper.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Update Endpoint Command

**Command:** `dotnet efn updateendpoint` or `dotnet efn uep`

**Description:** Update an endpoint with request, response, validator, and mapper.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Get Endpoint Command

**Command:** `dotnet efn getendpoint` or `dotnet efn gep`

**Description:** Get an endpoint with request, response, validator, and mapper.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### List Endpoint Command

**Command:** `dotnet efn listendpoint` or `dotnet efn lep`

**Description:** Create a list endpoint with request, response, validator, and mapper.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Delete Endpoint Command

**Command:** `dotnet efn deleteendpoint` or `dotnet efn dep`

**Description:** Create a delete endpoint with request, response, and validator.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--pluralName` or `-pn`: Plural name of the entity for CRUD operations. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--dataContext` or `-dc`: DataContext class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

## Basic Endpoints Commands

### Endpoint Command

**Command:** `dotnet efn endpoint` or `dotnet efn ep`

**Description:** Create an endpoint with request, response, validator, and mapper.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--method` or `-m`: HTTP method. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--entity` or `-e`: Name of the entity class. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Endpoint Without Mapper Command

**Command:** `dotnet efn endpointwithoutmapper` or `dotnet efn epwm`

**Description:** Create an endpoint with request, response, and validator.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--method` or `-m`: HTTP method. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Endpoint Without Response Command

**Command:** `dotnet efn endpointwithoutresponse` or `dotnet efn epwr`

**Description:** Create an endpoint with request and validator.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--method` or `-m`: HTTP method. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Endpoint Without Request Command

**Command:** `dotnet efn endpointwithoutrequest` or `dotnet efn epwreq`

**Description:** Create an endpoint with response.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--method` or `-m`: HTTP method. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)

### Endpoint Without Response and Request Command

**Command:** `dotnet efn endpointwithoutresponseandrequest` or `dotnet efn epwrreq`

**Description:** Create an endpoint.

**Options:**
- `--name` or `-n`: Name of the endpoint class. (Required)
- `--method` or `-m`: HTTP method. (Required)
- `--url` or `-u`: URL of the endpoint. (Required)
- `--output` or `-o`: Path of the endpoint. (Optional)
- `--group` or `-g`: Endpoint group class name. (Optional)
- `--authorization` or `-auth`: Permission-based authorization. (Optional, Default: `false`, Values: `true`/`false`)
- `--permission` or `-per`: Permission name. (Optional)