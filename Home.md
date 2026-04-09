# duke-identity-tools

A zero-dependency TypeScript client for Duke University's LDAP identity services.

## Getting Started

### Installation

```bash
bun add duke-identity-tools
```

### Creating a Client

```ts
import { DukeIdentityClient } from "duke-identity-tools";

const duke = new DukeIdentityClient({ apiKey: "your-access-token" });
```

You can get an API key from Duke's [Streamer API](https://streamer.oit.duke.edu).

### Configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `apiKey` | `string` | (required) | Your Duke Streamer API access token |
| `baseUrl` | `string` | `https://streamer.oit.duke.edu` | API base URL |
| `timeout` | `number` | `10000` | Request timeout in milliseconds |

## Available Methods

| Method                      | Returns    | Description                  | Docs                             |
|-----------------------------|------------|------------------------------|----------------------------------|
| `fetchByNetId(netId)`       | `Person[]` | Look up a person by NetID    | [fetchByNetId](fetchByNetId)     |
| `fetchByDuid(duid)`         | `Person`   | Look up a person by DUID     | [fetchByDuid](fetchByDuid)       |
| `fetchByLdapkey(ldapkey)`   | `Person`   | Look up a person by LDAP key | [fetchByLdapkey](fetchByLdapkey) |
| `search(query)`             | `Person[]` | Search for people by name    | [search](search)                 |

## Error Handling

All methods throw typed errors that extend `DukeIdentityError`:

| Error               | When                                                          |
|---------------------|---------------------------------------------------------------|
| `DukeApiError`      | The API returned a non-OK HTTP response (401, 404, 500, etc.) |
| `DukeTimeoutError`  | The request exceeded the configured timeout                   |
| `DukeIdentityError` | Invalid input or network failure                              |

```ts
import { DukeApiError, DukeTimeoutError } from "duke-identity-tools";

try {
  const people = await duke.fetchByNetId("vprice");
} catch (error) {
  if (error instanceof DukeApiError) {
    console.error(`HTTP ${error.statusCode}: ${error.statusText}`);
  } else if (error instanceof DukeTimeoutError) {
    console.error("Request timed out, try again");
  }
}
```

`DukeApiError` exposes `statusCode` and `statusText` so you can handle specific HTTP errors:

```ts
if (error instanceof DukeApiError && error.statusCode === 401) {
  console.error("Invalid API key");
}
```

## Types

### Person

Methods return either `Person` or `Person[]` depending on the endpoint. Some fields are only present in certain responses — `fetchByDuid` and `fetchByLdapkey` return the most detail, while `search` returns a subset.

```ts
interface Person {
  ldapkey: string;
  sn: string;             // Last name
  givenName: string;       // First name
  duid: string;            // Duke Unique ID
  netid: string;
  display_name: string;
  nickname?: string;
  titles?: string[];         // Job titles
  primary_affiliation?: string;
  emails?: string[];
  phones?: string[];
  department?: string;
  url: string;             // LDAP resource URL
}
```
