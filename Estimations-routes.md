# Estimations routes /estimations

## POST /

### Request body

```ts
{
    past_consumption: number,
    address_id: number,
    family_size: number,
    building_type: BuildingType,
    service_type: ServiceType,
    meters: [
        {
            meter_type: MeterType,
            value: number
        },
        {
            meter_type: MeterType,
            value: number
        }
    ],
    equipment: EquipmentType[]
}
```
