# fetchByNetId

Look up a person by their Duke NetID.

## Signature

```ts
duke.fetchByNetId(netId: string): Promise<readonly Person[]>
```

## Parameters

| Parameter | Type     | Description                                 |
|-----------|----------|---------------------------------------------|
| `netId`   | `string` | The Duke NetID to look up (e.g. `"vprice"`) |

## Returns

`Promise<readonly Person[]>` — An array of matching person records. Typically contains one result.

## Response Fields

The NetID endpoint returns all `Person` fields, including `nickname`, `primary_affiliation`, and `emails`.

## Example

```ts
const people = await duke.fetchByNetId("vprice");
const person = people[0];

console.log(person.display_name);        // "Vincent Price, Ph.D."
console.log(person.primary_affiliation); // "Staff"
console.log(person.emails);             // ["vincent.price@duke.edu"]
```

## Errors

| Error               | Cause                                                     |
|---------------------|-----------------------------------------------------------|
| `DukeIdentityError` | `netId` is empty or whitespace-only                       |
| `DukeApiError`      | API returned a non-OK response (e.g. 401 for bad API key) |
| `DukeTimeoutError`  | Request exceeded the configured timeout                   |

## Notes

- Leading and trailing whitespace is trimmed automatically
- Special characters are URL-encoded
