# Invoice routes /invoices

## GET /

### OK response

```ts
[
    {
        id: number,
        contract_id: number,
        supplier_id: number,
        price: number,
        tax: number,
        creation_date: Date,
        due_date: Date,
        period_start: Date,
        period_end: Date,
        status: INVOICE_STATUS,
        type: INVOICE_TYPE,
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        },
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
    }
]

export enum INVOICE_TYPE {
    ADVANCE = 1,
    DEBIT,
    CREDIT,
}

export enum INVOICE_STATUS {
    DUE = 1,
    LATE,
    PAID,
}
```

## GET /self

### OK response

```ts
[
    {
        id: number,
        contract_id: number,
        supplier_id: number,
        price: number,
        tax: number,
        creation_date: Date,
        due_date: Date,
        period_start: Date,
        period_end: Date,
        status: INVOICE_STATUS,
        type: INVOICE_TYPE,
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        },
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
        tariff: {
            id: number,
            customer_type: CustomerType,
            service_type: ServiceType,
            value: number,
        }
    }
]
```
