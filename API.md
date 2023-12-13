LibThingsLoadis designed to be embedded into the addons that use it.
The user should never have to worry about what version of the library they have, or even really be aware of the library’s existence.

Embedding the library is a fairly simple task. Simply include LibThingsLoad.xml in your addon’s files and add it into your TOC to be loaded.  
Make sure that you include [LibStub](https://wowpedia.fandom.com/wiki/LibStub) as well, and that it loaded before LibThingsLoad.

## Pulling the library into your addon


```lua
local ltl = LibStub("LibThingsLoad-1.0")
```
<br>

## The library methods

Creates a promise with a list of quests
```lua
local promise = ltl:Quests(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Creates a promise with a list of items
```lua
local promise = ltl:Items(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Creates a promise with a list of spells
```lua
local promise = ltl:Spells(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Creates a promise with all lists
```lua
local promise = ltl:Everythings([items, spells, quests])
```
| Arg    | Type  | Description                |
| ------ | ----- | -------------------------- |
| items  | table | item ID table ({1,2,3,4})  |
| spells | table | spell ID table ({1,2,3,4}) |
| quests | table | quest ID table ({1,2,3,4}) |
<br>
<br>

Creates a promise
```lua
local promise = ltl:CreatePromise()
```
<br>

## Promise methods

Adds a list of quests to the promise
```lua
promise:AddQuests(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Adds a list of items to the promise
```lua
promise:AddItems(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Adds a list of spells to the promise
```lua
promise:AddSpells(IDs)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | table, numbers    | {1,2,3,4} or 1,2,3,4     |
<br>
<br>

Adds a callback that will be called after all IDs have been loaded
```lua
promise:Then(callback)
```
| Arg    | Type              | Description              |
| ------ | ----------------- | ------------------------ |
| IDs    | function          | function(promise)        |
<br>
<br>

Adds a callback that will be called when any ID is loaded
```lua
promise:ThenForAll(callback)
```
| Arg      | Type     | Description              |
| -------- | -------- | ------------------------ |
| callback | function | `function(promise, id, loadType)`<br>`promise` - current promise<br>`id` - Loaded ID<br>`loadType` - type of id (quest, item, spell)|
<br>
<br>

Adds a callback that will be called when any ID is loaded or already cached
```lua
promise:ThenForAllWithCached(callback)
```
| Arg      | Type     | Description              |
| -------- | -------- | ------------------------ |
| callback | function | `function(promise, id, loadType)`<br>`promise` - current promise<br>`id` - Loaded ID<br>`loadType` - type of id (quest, item, spell)|
<br>
<br>

Adds a callback that will be called when loading any ID fails
```lua
promise:Fail(callback)
```
| Arg      | Type     | Description              |
| -------- | -------- | ------------------------ |
| callback | function | `function(promise, id, loadType)`<br>`promise` - current promise<br>`id` - Loaded ID<br>`loadType` - type of id (quest, item, spell)|
<br>
<br>

Adds a callback that will be called when loading any ID fails or has already failed
```lua
promise:FailWithChecked(callback)
```
| Arg      | Type     | Description              |
| -------- | -------- | ------------------------ |
| callback | function | `function(promise, id, loadType)`<br>`promise` - current promise<br>`id` - Loaded ID<br>`loadType` - type of id (quest, item, spell)|
<br>
<br>

Returns whether the quest ID is cached in the current promise
```lua
local isCached = promise:IsQuestCached(questID)
```
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| questID  | number   | quest ID    |

Returns
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| isCached | boolean  | quest is cached (`true` or `false`) |
<br>
<br>

Returns whether the item ID is cached in the current promise
```lua
local isCached = promise:IsItemCached(questID)
```
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| itemID   | number   | item ID     |

Returns
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| isCached | boolean  | item is cached (`true` or `false`) |
<br>
<br>

Returns whether the spell ID is cached in the current promise
```lua
local isCached = promise:IsSpellCached(questID)
```
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| spellID  | number   | spell ID     |

Returns
| Arg      | Type     | Description |
| -------- | -------- | ----------- |
| isCached | boolean  | spell is cached (`true` or `false`) |