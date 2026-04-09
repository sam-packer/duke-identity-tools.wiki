# fetchByDuid

Look up a person by their Duke Unique ID (DUID).

## Signature

```ts
duke.fetchByDuid(duid: string): Promise<Person>
```

## Parameters

| Parameter | Type     | Description                                  |
|-----------|----------|----------------------------------------------|
| `duid`    | `string` | The Duke Unique ID to look up (e.g. `"0788059"`) |

## Returns

`Promise<Person>` — A single person record.

## Response Fields

The DUID endpoint returns all `Person` fields, including `titles`, `phones`, and `department`.

## Example

```ts
const person = await duke.fetchByDuid("0788059");

console.log(person.display_name); // "Vincent Price, Ph.D."
console.log(person.department);   // "University Officers (Confidential)"
console.log(person.titles);       // ["Walter Hines Page Distinguished Professor of Public Policy and Political Science"]
```

## Errors

| Error               | Cause                                                     |
|---------------------|-----------------------------------------------------------|
| `DukeIdentityError` | `duid` is empty or whitespace-only                        |
| `DukeApiError`      | API returned a non-OK response (e.g. 401 for bad API key) |
| `DukeTimeoutError`  | Request exceeded the configured timeout                   |

## Notes

- Leading and trailing whitespace is trimmed automatically
- Special characters are URL-encoded
