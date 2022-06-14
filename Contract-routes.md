# Contract routes /contracts

## GET /

### OK response

```ts
{
    [
        id: number,
        user_id: number,
        start_date: Date | null,
        end_date: Date | null,
        estimation_id: number,
        tariff: {
            customer_type: string,
            service_type: ServiceType,
            value: number,
        },
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        }
    ]
}
```

## GET /self

### OK response

```ts
{
    [
        id: number,
        user_id: number,
        start_date: Date | null,
        end_date: Date | null,
        estimation_id: number,
        tariff: {
            customer_type: string,
            service_type: ServiceType,
            value: number,
        },
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        }
    ]
}
```

## GET /contract_id

### OK response

```ts
{
    id: number,
    user_id: number,
    start_date: Date | null,
    end_date: Date | null,
    estimation_id: number,
    tariff: {
        customer_type: string,
        service_type: ServiceType,
        value: number,
    },
    address: {
        id: number,
        street: string,
        city_id: number,
        house_number: string,
        country: string, // Only belgium
    }
}
```
