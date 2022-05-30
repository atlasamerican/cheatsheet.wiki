# Objects
* [`Command definition`](#reference-command)
* [`Section definition`](#reference-section) (root object)


---------------------------------------
<a name="reference-command"></a>
## Command definition

**`Command definition` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**name**|`string`|Command name--corresponds to tldr page| &#10003; Yes|
|**description**|`string`|Command description| &#10003; Yes|
|**example**|`string`|Command example--defaults to 'name' if omitted|No|

Additional properties are not allowed.

### Command.name

Command name--corresponds to tldr page

* **Type**: `string`
* **Required**:  &#10003; Yes

### Command.description

Command description

* **Type**: `string`
* **Required**:  &#10003; Yes

### Command.example

Command example--defaults to 'name' if omitted

* **Type**: `string`
* **Required**: No




---------------------------------------
<a name="reference-section"></a>
## Section definition

**`Section definition` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**section**|`string`|Section name| &#10003; Yes|
|**commands**|`Command` `[]`|List of commands| &#10003; Yes|

Additional properties are not allowed.

### Section.section

Section name

* **Type**: `string`
* **Required**:  &#10003; Yes

### Section.commands

List of commands

* **Type**: `Command` `[]`
* **Required**:  &#10003; Yes