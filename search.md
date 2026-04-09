# search

Search for people in Duke's LDAP directory by name.

## Signature

```ts
duke.search(query: string): Promise<readonly Person[]>
```

## Parameters

| Parameter | Type     | Description                               |
|-----------|----------|-------------------------------------------|
| `query`   | `string` | The search query (e.g. `"Vincent Price"`) |

## Returns

`Promise<readonly Person[]>` — An array of matching person records. May return multiple results.

## Response Fields

The search endpoint returns a subset of `Person` fields. The optional fields (`nickname`, `primary_affiliation`, `emails`) may not be present in search results. Use `fetchByNetId` if you need the full record.

## Example

```ts
const results = await duke.search("Vincent Price");

for (const person of results) {
  console.log(`${person.display_name} (${person.netid})`);
}
// "Vincent Price, Ph.D. (vprice)"
```

### Getting full details from search results

```ts
const results = await duke.search("Price");
const full = await duke.fetchByNetId(results[0].netid);

console.log(full[0].emails); // ["vincent.price@duke.edu"]
```

## Errors

| Error               | Cause                                                     |
|---------------------|-----------------------------------------------------------|
| `DukeIdentityError` | `query` is empty or whitespace-only                       |
| `DukeApiError`      | API returned a non-OK response (e.g. 401 for bad API key) |
| `DukeTimeoutError`  | Request exceeded the configured timeout                   |

## Notes

- Leading and trailing whitespace is trimmed automatically
- Spaces in the query are URL-encoded automatically
