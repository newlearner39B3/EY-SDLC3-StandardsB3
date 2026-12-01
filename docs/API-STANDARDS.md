# API Standards

## Routes

Use the existing product collection prefix:

- `GET /health`
- `GET /api/products`
- `GET /api/products/{product_id}`
- `GET /api/products/low-stock`

## Requests

- Use FastAPI query parameters and Pydantic models.
- Search: trim whitespace and perform case-insensitive substring matching.
- Low-stock threshold: integer with `ge=0`, default `5`.
- Product IDs: integer path values.

## Responses

- Use `response_model=list[Product]` for catalogue lists.
- Use `response_model=Product` for a single product.
- Use integers for IDs and stock quantities.
- Use floating-point prices in INR.
- Include `active` through the Pydantic model contract.

## Errors

The existing missing-product response is:

```json
{"detail": "Product not found"}
```

Status `404` is required for a missing product. FastAPI validation failures remain explicit and do not expose implementation details.

## Compatibility

Document and test:

- field additions and removals;
- status code changes;
- response type changes;
- query parameter changes;
- route changes;
- CORS changes.
