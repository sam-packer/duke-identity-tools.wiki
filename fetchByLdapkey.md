# fetchByLdapkey

Look up a person by their LDAP key (UUID).

## Signature

```ts
duke.fetchByLdapkey(ldapkey: string): Promise<Person>
```

## Parameters

| Parameter  | Type     | Description                                                        |
|------------|----------|--------------------------------------------------------------------|
| `ldapkey`  | `string` | The LDAP key to look up (e.g. `"ede5ea33-6ab2-4809-9f88-5aa40a2b00ac"`) |

## Returns

`Promise<Person>` — A single person record.

## Response Fields

The LDAP key endpoint returns all `Person` fields, including `titles`, `phones`, and `department`.

## Example

```ts
const person = await duke.fetchByLdapkey("ede5ea33-6ab2-4809-9f88-5aa40a2b00ac");

console.log(person.display_name); // "Vincent Price, Ph.D."
console.log(person.phones);       // ["+1 919 684 2424"]
```

### Chaining from search results

Every person record includes an `ldapkey` field. You can use search or NetID lookup to find someone, then fetch their full details:

```ts
const results = await duke.search("Price");
const full = await duke.fetchByLdapkey(results[0].ldapkey);

console.log(full.department); // "University Officers (Confidential)"
```

## Errors

| Error               | Cause                                                     |
|---------------------|-----------------------------------------------------------|
| `DukeIdentityError` | `ldapkey` is empty or whitespace-only                     |
| `DukeApiError`      | API returned a non-OK response (e.g. 401 for bad API key) |
| `DukeTimeoutError`  | Request exceeded the configured timeout                   |

## Notes

- Leading and trailing whitespace is trimmed automatically
- Special characters are URL-encoded
