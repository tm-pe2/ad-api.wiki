# Invoice routes /invoices

## GET /

### OK response

```ts
[
    {
        id: number,
        user: {
            id: number,
            first_name: string,
            last_name: string,
            email: string,
            phone: string,
            address: {
                id: number,
                street: string,
                city_id: number,
                house_number: string,
                country: string, // Only belgium
            },
        },
        contract_id: number,
        date: Date,
        status: PlanningStatus,
    }
]
```

## PATCH /invoice_id

### Request

```ts
{
    id: number,
    status: PlanningStatus,
}
```
