# DB Schema

For the hackathon, we built a [mock-DB using json files](https://github.com/aymanjebril2/finanseer/blob/master/server/db/fileDB.js) on the app server to persist data in order to not worry about provisioning DB resources. The below schema is what we intended to use, and what we did use (note crossed-out columns).

In the future, should we expand the functionality of this application, the DB file can be replaced with a proper interface layer.

## User Information

| Column Name | Type   | Nullable |
|-------------|--------|----------|
| id          | string | false    |
| salt        | string | false    |
| email       | string | false    |
| password    | string | false    |
| firstName   | string | false    |
| lastName    | string | false    |
| ~created~   | ~time~ | ~false~  |
| ~lastLogin~ | ~time~ | ~true~   |

NOTE: depending on the DB we choose to use, types may change

## Financial Items

| Column Name | Type   | Nullable | Notes |
|-------------|--------|----------|-------|
| id          | string | false    | |
| userId      | string | false    | foreign key to userTable |
| ~name~      | ~string~ | ~false~ | |
| value       | number | false    | |
| category    | string | false    | |
| timestamp   | time   | false    | |

NOTE: unless we want negative income or positive expenses, we can abstract away the type and just factor in positive/negative values