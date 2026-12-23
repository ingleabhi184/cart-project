# Product catalogue and shopping cart

React 19 · Redux Toolkit · React Router · Axios · Tailwind CSS · Vite

A frontend exercise in deciding where state belongs. The product form owns its draft fields. Redux shares cart items across routes. A mock REST service stores catalogue entries.

## Follow one product through the app

| Step | Inspect | What happens |
| --- | --- | --- |
| Create | [Create.jsx](src/pages/Create.jsx) | The form submits a name, description and image URL with Axios. A successful response returns the user to the catalogue. |
| Select | [Product.jsx](src/pages/Product.jsx) | The product detail view dispatches an add action with the selected item. |
| Remove | [Cart.jsx](src/pages/Cart.jsx) | The cart reads the shared state and dispatches a remove action with the product ID. |
| Navigate | [App.jsx](src/App.jsx) | Routes cover the catalogue, product details, creation, updates, cart and a fallback page. |

## Scope

This is a shopping cart prototype. Checkout and payment processing are outside its scope. Catalogue requests depend on a hosted mock service. Use your own test endpoint before writing data and avoid entering personal information.

## Run locally

With Node.js 22 and npm installed, run the following commands and open the local URL printed by Vite.

```sh
git clone https://github.com/ingleabhi184/cart-project.git
cd cart-project
npm install
npm run dev
```

Use `npm run build` for a production build and `npm run preview` to inspect the output locally.

## Manual check

Select an existing item, add it to the cart, switch routes and return to the cart. Remove the item and verify that the remaining list updates.

## License

MIT
