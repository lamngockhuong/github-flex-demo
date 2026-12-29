# github-flex-demo

Sample content used to take the screenshots of [GitHub Flex](https://github.com/lamngockhuong/github-flex), a browser extension for GitHub. All names and numbers here are made up.

## Checkout API

| Endpoint | Method | Description | Request body | Success response | Error codes | Auth | Rate limit | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/v1/carts` | POST | Create an empty cart for a guest or a signed-in customer | `currency`, `locale` | `201` with the new cart | `400`, `429` | Public key | 100 per minute | Storefront team |
| `/v1/carts/{id}/items` | POST | Add a product to the cart and recalculate the totals | `sku`, `quantity` | `200` with the updated cart | `404`, `409`, `422` | Public key | 300 per minute | Storefront team |
| `/v1/checkout` | POST | Start checkout and reserve stock for fifteen minutes | `cart_id`, `email` | `201` with a checkout session | `409`, `422` | Session token | 60 per minute | Payments team |
| `/v1/payments` | POST | Charge the selected payment method for the session | `session_id`, `method` | `202` while the charge is pending | `402`, `409` | Session token | 30 per minute | Payments team |
| `/v1/orders/{id}` | GET | Read an order with its payment and delivery status | None | `200` with the order | `403`, `404` | Session token | 600 per minute | Orders team |
| `/v1/refunds` | POST | Refund an order in full or for selected items only | `order_id`, `items` | `202` with the refund | `403`, `409` | Secret key | 20 per minute | Payments team |

## Dashboard

![Checkout performance dashboard with sample data](images/checkout-dashboard.png)
