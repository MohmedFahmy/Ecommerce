# Ecommerce API

A small products API for an ecommerce app: list products, add a product, delete a product. Node.js and Express on MongoDB through Mongoose.

> The code lives on the `master` branch. `main` only holds this README.

## Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/products` | All products |
| POST | `/products` | Add a product (`productName`, `productPrice`, `productDetails`) |
| DELETE | `/products/:id` | Delete a product |

A product is `{ name, price, details }`.

## Configuration

The connection string is read from the environment, never from the code:

```bash
cp .env.example .env      # then put your MongoDB URI in MONGO_URI
npm install
npm start                 # listens on PORT, or 8080
```

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string. Required. |
| `PORT` | HTTP port. Defaults to `8080`. |

## Notes

This was an early project. It has no authentication, so the write endpoints are open; the version I maintain now is [MohmedFahmy/courses](https://github.com/MohmedFahmy/courses).
