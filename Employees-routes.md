# Employees routes /employees

## GET /

### OK response

```ts
[
    {
        id: number,
        hire_date: Date,
        salary: number,
        first_name: string,
        last_name: string,
        birth_date: Date,
        email: string,
        phone_number: string,
        national_registry_number: string,
        active: boolean,
        addresses: [
            {
                id: number,
                street: string,
                city_id: number,
                house_number: string,
                country: string, // Only belgium
            }
        ],
        roles: UserRole[],
    }
]
```

## GET /user_id

### OK response

```ts
{
    id: number,
    hire_date: Date,
    salary: number,
    first_name: string,
    last_name: string,
    birth_date: Date,
    email: string,
    phone_number: string,
    national_registry_number: string,
    active: boolean,
    addresses: [
        {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        }
    ],
    roles: UserRole[],
}
```

## POST /

### Request body

```ts
{
    first_name: string,
    last_name: string,
    birth_date: Date,
    email: string,
    phone_number: string,
    password: string,
    national_registry_number: string,
    addresses: [
        {
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        }
    ],
    roles: UserRole[],
    hire_date: Date,
    salary: number
}
```

### Errors

- 400 bad request, bad request data
- 500 query failed

## PUT /user_id

### Request body

```ts
{
    id: number,
    first_name: string,
    last_name: string,
    birth_date: Date,
    email: string,
    phone_number: string,
    password: string,
    national_registry_number: string,
    active: boolean,
    addresses: [
        {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        }
    ],
    roles: UserRole[],
    hire_date: Date,
    salary: number
}
```
