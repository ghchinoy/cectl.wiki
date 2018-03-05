
## What commands are available and how do I get help?

To see what commands are available, type `cectl` by itself 
You can also add `--help` after any command to see more information
Remember, you can add `--profile` to any command to specify which environment/account profile to use.

```
  elements          Manage Elements on the Platform
    docs        Output the OAI Specification documentation for the Element
    export      Export the Element JSON
    import      Import an Element json to the Platform
    instances   List the Instances of an Element
    list        List Elements on the Platform
    metadata    Display Metadata of an Element

  executions        Manage Formula Instance Executions
    cancel      Cancel a Formula Instance Execution by ID
    details     Show details of a Formula Instance Execution by ID
    list        list executions for instance id
    retry       retry an execution

  formula-instances Manage Formula Instances
    create      creates an instance of a Formula, given a Formula ID
    delete      deletes a Formula Instance
    trigger     invoke a Formula Instance

  formulas          Manage formulas on the platform
    activate    Activate a Formula template
    deactivate  Deactivate a Formula template
    delete      Delete a specific Formula template
    details     Output details of a Formula template
    import      Imports a Formula to the platform
    instances   List Instances associated with a specific Formula
    list        lists available formulas on the plaform

  help              Help about any command

  hubs              Hub management
    list        list available hubs

  info              Information about this account

  instances         Manage Instances of Elements on the Platform
    definitions     Show all definitions for this Instance
    delete          Delete an Element Instance
    details         Details about an Instance
    docs            Output the OAI Specification documentation for the Element Instance
    list            List Instances on Platform
    operation       Show operation schema definition
    test            Test Element Instances
    transformations Show the transformations mapped to an Instance

  jobs              Manage jobs on the platform
    list        list jobs on platform

  profiles          Manage profiles
    add         add a new profile
    list        lists available profiles
    set         sets a profile to be the default profile

  resources         Manage common resources
    definition  detailed definition of a resource
    delete      deletes common object resource
    import      import a common resource
    list        lists common object resources

  users             Manage users on the platform
    list        list the users on the platform
    
  version           version of cectl
```

## Changing Profile/Environment/Account Targets
`profiles set <profilename>` will set the default profile to the profile indicated, that way, you don't have to add the `--profile` flag to every command when working with a particular account

## Importing and Exporting

See below for specific examples, but here's a quick table:

| Command           | Import | Export            | Create   | Delete   |
|-------------------|--------|-------------------|----------|----------|
| `elements`          | `import` | `export`            | N/A      | (delete) |
| `formulas`          | `import` | `details --json`    | N/A      | `delete`   |
| `resources`         | `import` | `definition --json` | `add` (deprecated)     | `delete`   |
| `transformations`   | (`import`, `add`) | | (`delete`) |
| `instances`         | N/A    | N/A               | (create) | `delete`   |
| `formula-instances` | N/A    | N/A               | (create) | `delete`   |

Commands in parentheses don't exist (yet).

## Exporting an Element
Use the convention `<element_name>.element.json` when exporting.

Example, exporting the "e-conomicv2" element:

```
$ cectl elements export e-conomicv2 > e-conomicv2.element.json
```

## Importing an Element

Import an Element json into a new environment

```
$ cectl elements import e-conomicv2.element.json --profile anotheraccount
```

## Deleting an Element Instance

The `instances delete <elementInstanceId>` command will remove an Element Instance from the Platform.

See the Element Instances available with `instances list`

## Exporting a Formula

Use the `formula details` with the `--json` flag to export a Formula template

Use the convention `<formula_name>.formula.json` when exporting.

Example, exporting a "mock endpoint" Formula (after obtaining the Formula ID with `cectl formulas list`):

```
$ cectl formulas details 31764 --json > mock_endpoint.formula.json
```

## Getting OAI Resource Operations from an OAI (either `elements` or `instances`), using `jq`:

```
cectl instances docs 59939 | jq -e '..|.operationId? | select (.!=null)'
```


## Importing a Formula

The following is an example of importing a Formula json into the current account profile.

```
$ cectl formulas import mock_endpoint.formula.json
```

## Delete a Formula Template

The `formulas delete <formulaId>` command removes a Formula template from the Platform

## Delete a Formula Instance

After obtaining a Formula Instance ID using `formulas instances <formulaId>` use `formula-instances delete <formulaInstanceId>` to delete it

## Trigger a Formula Instance

You can trigger a manually triggered Formula with `cectl`

* Obtain a Formula template's ID via `formulas list`
* Find a Formula Instance from the list `formulas instances <formulaID>`
* Trigger a Formula Instance with `formula-instances trigger <formulaInstanceID> [-data <string>]`
* The result of the above command will be a Formula Instance Execution ID
* See the result via `executions details <formulaInstanceExecutionID> --json`

Provide an optional JSON body as a string with the optional `-d` or `--data` flag; if left off, the trigger body default to `{}`

Note `--json` is needed on `execution details` as the command outputs the raw json log and has no corresponding text output.

## Cancel a Formula Instance Execution

Obtain the Formula Execution ID and issue a cancel command via `executions cancel <executionID>`

Example:

```
EXECID=`cectl formula-instances trigger 199704 --profile apitester -t` && cectl executions cancel $EXECID --profile apitester
```

## Exporting a Common Resource Object

Use the `resources definition <name>` with the `--json` flag for exporting a resource.

Use the convention `<cro_name>.cro.json` when exporting.

Example, exporting "myTicket" Common Resource Object (after obtaining the name with `resources list`):

```
$ cectl resources definition myTicket --json > myTicket.cro.json
```

## Importing a Common Resource Object

Import a virtual data object by providing a name for the object and the path to the JSON for the object.

```
$ cectl resources import myTicket myTicket.cro.json --profile anotheraccount
```

The older format `resources add` is deprecated, but still available.

## Delete a Common Resource Object

The `resources delete <name>` removes a resource from the Platform

## Transformations & Resources, the different ways to look at them

With no flag, `transformations list` shows brief info about transformations, which is essentially a list of Common Resource Objects:

```
$ cectl transformations list
     RESOURCE    |    LEVEL     | # FIELDS
+----------------+--------------+----------+
  AnotherContact | organization |        8
  Concessions    | organization |        4
  common-contact | organization |       11
  myTicket       | organization |        3
  v1_resource    | organization |        1
```

Giving `transformations list` the flag `--with-elements` results in a list that displays the Transformations with their associated **Elements** 

```
$ cectl transformations list --with-elements
     RESOURCE    |    LEVEL     | # FIELDS |            ELEMENTS
+----------------+--------------+----------+--------------------------------+
  AnotherContact | organization |        8 | 0 []
  Concessions    | organization |        4 | 1 [airportconcessions]
  common-contact | organization |       11 | 11 [sfdc eloqua
                 |              |          | shopify marketo closeio
                 |              |          | dynamicscrmadfs concur marketo
                 |              |          | dynamicscrmadfs marketo
                 |              |          | dynamicscrmadfs]
  myTicket       | organization |        3 | 2 [autotaskhelpdesk
                 |              |          | servicenowoauth]
  v1_resource    | organization |        1 | 1 [sfdc]
```

There's another way to look at Resources, and that's via `resources list`, which will show the **Element Instances** to which the Common Resource Object is mapped

```
$ cectl resources list
       NAME      | MAPPED INSTANCES | #  |                  FIELDS
+----------------+------------------+----+------------------------------------------+
  myTicket       |                0 |  3 |  [short, id, long]
  Concessions    | 1 [60304]        |  4 |  [name, location, id, airport]
  v1_resource    | 1 [53496]        |  1 |  [name]
  common-contact | 2 [61904, 62675] | 11 |  [country, firstName, lastName, city,
                 |                  |    | phone, street, postalCode, name, id,
                 |                  |    | state, email]
  AnotherContact |                0 |  8 |  [address.postalCode, address.city,
                 |                  |    | address.state, name, address.line1,
                 |                  |    | client, id, createDate]
```

## How many Elements are OAuth ones?

Using cectl plus our friend [jq](https://stedolan.github.io/jq/manual/) ...

```
$ cectl elements list --json | jq '.[]|.typeOauth' -r | sort | uniq -c

 142 false
  26 true
```

## What's in this account?

Use `cectl info`

Example output

```
$ cectl info --profile achievers-poc

2018/01/20 12:55:08 Formula 19425 is malformed, no trigger present
Formulas: 7
 18700  2 achievement sync
 19001  1 achievement sync - one branch
 19029  2 Closed Won --> Post Achievement
 19030  1 Post Achievement --> Slack message
 19259  0 Closed Won --> Post Achievement 1.5
 19425  0 Test Formula (Amanda)
 19436  0 My Instagram - Test Instance - Lankesh
Custom Elements: 2
   ID  |     KEY      |   NAME    |     HUB      | CONFIGS | PRIVATE | ACTIVE | EXTENDABLE
+------+--------------+-----------+--------------+---------+---------+--------+------------+
  8515 | limeade      | limeade   | humancapital |       4 | true    | false  | false
  8761 | achieverspoc | Achievers | employee     |       8 | true    | true   | false
Element Instances: 5
  75084           sfdc demo sfdc
  73479   achieverspoc demo_eight sandbox
  73477          slack super-awesome-demo
  73497           sfdc luke dev env
  70925        limeade limeade instance
Common Resource Objects
           NAME          | MAPPED INSTANCES | # |                  FIELDS
+------------------------+------------------+---+------------------------------------------+
  myContact              |                0 | 3 |  [firstName, lastName, emailAddress]
  OpportunityAchievement |                0 | 5 |  [amount, creator, link, description,
                         |                  |    | participants]
Users
   ID  |       NAME        |                   EMAIL                   | LAST LOGIN | ACTIVE
+------+-------------------+-------------------------------------------+------------+--------+
  4765 | achievers sandbox | salesdemo+achievers@cloud-elements.com    | 2018-01-11 | true
  4510 | achievers poc     | salesdemo+achieverspoc@cloud-elements.com | 2018-01-19 | true
```

## Exporting All Formulas, Resources, and Transformations

It'd be great if there was a single command within cectl to do this... and now there is!

`molecules export` - this exports all the Formulas, Common Resource Objects, and Transformations

* `cectl molecules export resources` - only the Resources
* `cectl molecules export formulas` - only the Formulas
* `cectl molecules export transformations` - only the Transformations

Example

![](https://cl.ly/1z1i270S0c2l/Screen%20Recording%202018-02-03%20at%2007.47%20PM.gif)


You can still use a bash script that uses a series of `cectl` commands: [export_all](https://github.com/ghchinoy/cectl/tree/master/scripts). This is an example exporting a particular account:

```bash
$ ./export_all achievers-poc

Exporting all ...
Created ./formulas with 7 formulas
Created ./resources with 2 cros
```

## Test Element Instances

`instances test` will hit the `/ping` endpoint of each Element Instance and report the non-200 status code returning ones, providing the Element Instance ID so that, if one chooses, they may do a `instances delete <id>` to remove the Instance

Reference: [issue #1](https://github.com/ghchinoy/cectl/issues/1)

Example

```
$ cectl instances test --profile staging

Checking 15 instances
73224 HubSpot CRM (Dev HubSpot) 400 Bad Request
46906 Salesforce-clone Beta (Quickstart Salesforce) 401 Unauthorized
66614 Salesforce Sales Cloud (Dev SFDC) 401 Unauthorized
54992 Azure Data Lake (CE Azure Data Lake Instance) 503 Service Unavailable
11/15 200
```

## List endpoints and methods of OAI with JQ

Although not strictly `cectl`, this is a little jq to dump out all the endpoints and methods per endpoint from an OAI JSON.

The OAI JSON can be obtained, for an Instance, via `cectl instances docs <id>`, or for an Element, `cectl elements docs <id|key>`, then pipe to

```
jq '.paths | to_entries[] | [.key, (.value | to_entries[] | .key)]' -r
```

Example:

```
$ cectl instances docs 67460 --profile staging | jq '.paths | to_entries[] | [.key, (.value | to_entries[] | .key )] | @csv' -r

"/bulk/query","post"
"/bulk/{id}/cancel","put"
"/bulk/{id}/errors","get"
"/bulk/{id}/status","get"
"/bulk/{id}/{objectName}","get"
"/bulk/{objectName}","post"
"/contacts","post","get"
"/contacts/{id}","patch","get","delete"
"/incidents","post","get"
"/incidents/{id}","patch","get","delete"
"/incidents/{id}/comments","put"
"/incidents/{incidentId}/comments/{id}","patch","get"
"/objects","get"
"/objects/{objectName}/metadata","get"
"/organizations","post","get"
"/organizations/{id}","patch","get","delete"
"/ping","get"
"/time-entries","post","get"
"/time-entries/{id}","patch","get","delete"
"/{objectName}","get","post"
"/{objectName}/{objectId}","delete","get","patch","put"
"/{objectName}/{objectId}/{childObjectName}","get","post"
"/{objectName}/{objectId}/{childObjectName}/{childObjectId}","delete","get","patch","put"
```