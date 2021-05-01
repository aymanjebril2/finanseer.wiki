# DB Schema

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