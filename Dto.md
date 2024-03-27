# Create a new Dto

All Dtos are located in `src/dto`. 

## Naming 

### File name

Dtos should follow the following naming convention:

```
example.dto.ts
```
Or 
```
example.entity.ts
```

This is because of automatic documentation with swagger.

### class name

Dto classes should always start with an uppercase like:

```ts
export class ExampleDto {
    id: number;
    name: string;
    description: string;
}
```

Properties should use camel case like `description` or `aLongPropertyName`.
