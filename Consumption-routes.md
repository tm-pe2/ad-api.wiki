# Consumption routes /consumption

## GET /self

### OK response

```ts
    id: number,
    consumed_value: number,
    calculate_date: Date,
    customer: {
        id: number,
        first_name: string,
        last_name: string,
        birth_date: Date,
        email: string,
        phone_number: string,
        national_registry_number: string,
        customer_type: CustomerType,
        active: boolean,
        roles: UserRole[],
    },
    address: Address,
    meter: {
        id: number,
        meter_type: string,
        physical_id: string,
        index_value: number,
        read_date: Date,
    }
```

## GET /:user_id

### OK response

```ts
{
    id: number,
    consumed_value: number,
    calculate_date: Date,
    customer: {
        id: number,
        first_name: string,
        last_name: string,
        birth_date: Date,
        email: string,
        phone_number: string,
        national_registry_number: string,
        customer_type: CustomerType,
        active: boolean,
        roles: UserRole[],
    },
    address: Address,
    meter: {
        id: number,
        meter_type: string,
        physical_id: string,
        index_value: number,
        read_date: Date,
    }
}
```

## POST

### Request body

```ts
{
    read_date: Date,
    meters: [
        {
            meter_type: string,
            physical_id: string,
            index_value: number,
        }
    ]
}
```

### Errors

- 400 bad request, bad request data
- 500 query failed