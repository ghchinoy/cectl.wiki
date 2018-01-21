## Getting Help
To see what commands are available, type cectl 
You can also add `--help` after any command to see more information
Remember, you can add `--profile` to any command to specify which environment/account profile to use.

## Changing Profile/Environment/Account Targets
`cectl profiles set <profilename>` will set the default profile to the profile indicated, that way, you don't have to add the `--profile` flag to every command when working with a particular account

## Exporting an Element
Use the convention `<element_name>.element.json` when exporting.

Example, exporting the "e-conomicv2" element:

```
$ cectl elements export e-conomicv2 > e-conomicv2.element.json
```

## Exporting a Formula

Use the convention `<formula_name>.formula.json` when exporting.

Example, exporting a "mock endpoint" Formula (after obtaining the Formula ID with `cectl formulas list`):

```
$ cectl formulas details 31764 --json > mock_endpoint.formula.json
```

## Importing a Formula

The following is an example of importing a Formula json into the current account profile.

```
$ cectl formulas import mock_endpoint.formula.json
```

## Exporting a Common Resource Object

Use the convention `<cro_name>.cro.json` when exporting.

Example, exporting "myTicket" Common Resource Object (after obtaining the name with `cectl resources list`):

```
$ cectl resources definition myTicket --json > myTicket.cro.json
```

## How many Elements are OAuth ones?

Using cectl plus our friend jq ...

```
$ cectl elements list --json | jq '.[]|.typeOauth' -r | sort | uniq -c

 142 false
  26 true
```

## What's in this account?
Use cectl info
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

## Exporting All Formulas, Resources

It'd be great if there was a single command within cectl to do this.

Until there's a built-in command, use a series of cectl commands, in a bash script, [export_all](https://github.com/ghchinoy/cectl/tree/master/scripts). This is an example exporting a particular account:

```bash
$ ./export_all achievers-poc

Exporting all ...
Created ./formulas with 7 formulas
Created ./resources with 2 cros
```

## Test Element Instances

`cectl instances test` will hit the `/ping` endpoint of each Element Instance and report the non-200 status code returning ones
