# Invoice routes /invoices

## GET /

### OK response

```ts
interface {
    first_name: string,
    last_name: string,
    price: number,
    due_date: Date,
    tax: number
}
```

## GET /self

### OK response

```ts
{
  interface {
    first_name: string,
    last_name: string,
    price: number,
    due_date: Date,
    tax: number
}  
}
```
