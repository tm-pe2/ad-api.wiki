# Supplier routes /supplier

## GET /

### OK response

```ts
[
    {
        id: number,
        company_name: string,
        vat_number: string,
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        },
        service_type: string,
    }
]
```

## GET /supplier_id

### OK response

```ts
{
        id: number,
        company_name: string,
        vat_number: string,
        address: {
            id: number,
            street: string,
            city_id: number,
            house_number: string,
            country: string, // Only belgium
        },
        service_type: string,
}
```

## POST /

### Request body

```ts
{
        company_name: string,
        vat_number: string,
        address: {
            street: string,
            city_id: number,
            house_number: string,
        },
        service_type: string,
}
```

### Errors

- 400 bad request, bad request data
- 500 query failed

## PUT /

### Request body

```ts
{
        id: number,
        company_name: string,
        vat_number: string,
        address: {
            street: string,
            city_id: number,
            house_number: string,
        },
        service_type: string,
}
```
