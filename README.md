# Voltix – Electronics Shopping Website

Voltix is a front-end electronics shopping website built using React as part of our Front End Engineering course. It provides a simple e-commerce experience where users can browse electronics, explore product details, add items to their cart, manage a wishlist, create an account, and place demo orders.

The project focuses on implementing real-world e-commerce features using React, reusable components, React Hooks, browser storage, and REST APIs.

## Project Team

**Team Members:**
- Amarinder Singh
- Yashkaran Singh
- Arnav Sharma

**Course:** B.E. Computer Science Engineering  
**University:** Chitkara University  
**Subject:** Front End Engineering

## Features

### Shopping Experience
- Browse trending products and explore deals on the homepage.
- View a deal countdown timer.
- Search and filter products by category, brand, price, and rating.
- View detailed product information, including multiple images, specifications, and reviews.
- Check delivery availability using a pincode.

### Cart & Checkout
- Add and remove products from the shopping cart.
- Save products to a wishlist.
- Apply promotional codes at checkout.
- Check delivery information.
- Place demo orders without making real payments.

### User Account
- Create a new account.
- Log in using saved account details.
- Maintain cart, wishlist, and order information using browser storage.

### Chatbot
- An integrated chatbot to help users with common questions.
- Provides information about shipping, order tracking, and other basic queries.

## Technologies Used

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| React Router | Navigation and routing |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| HTML & CSS | Structure and styling |
| localStorage | Saving cart, wishlist, users, and orders |
| REST API | Fetching product and pincode information |
| Vitest | Unit testing |
| React Testing Library | Component testing |

### React Concepts Implemented

The project uses several React Hooks and concepts:

- `useState` – Managing component state.
- `useEffect` – Handling side effects and API calls.
- `useContext` – Sharing global application state.
- `useRef` – Maintaining references to DOM elements.
- `useMemo` – Optimizing expensive calculations.
- `useCallback` – Memoizing functions.
- `React.lazy` – Lazy loading components.
- `Suspense` – Handling lazy-loaded components.

Other concepts include asynchronous JavaScript, Promises, `async/await`, reusable components, conditional rendering, and state management.

## Project Structure

```text
Voltix/
│
├── public/
│   ├── images/                  # Product images
│   └── api/
│       └── products.json        # Product catalogue
│
├── src/
│   ├── pages/                   # Application pages
│   ├── components/              # Reusable UI components
│   ├── context/
│   │   └── StoreContext.jsx     # Global application state
│   │
│   ├── lib/
│   │   ├── api.js               # API requests
│   │   ├── helpers.js           # Helper functions and localStorage
│   │   ├── server.js            # Simulated server using Promises
│   │   └── chatbot.js           # Chatbot responses
│   │
│   └── __tests__/               # Application tests
│
├── .github/
│   └── workflows/
│       └── deploy.yml           # GitHub Actions deployment
│
├── package.json
└── README.md
```

## Getting Started

Follow these steps to run Voltix locally.

### Prerequisites

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project folder**

```bash
cd Voltix
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL displayed in your terminal. By default, Vite usually runs at:

```text
http://localhost:5173
```

### Production Build

To create an optimized production build:

```bash
npm run build
```

## APIs Used

Voltix uses the following APIs to provide dynamic functionality.

| Request | Purpose |
|---|---|
| `GET /api/products.json` | Loads the product catalogue, including loading, empty, error, and retry states. |
| `GET https://api.postalpincode.in/pincode/{pin}` | Checks delivery availability and automatically fills city and state information during checkout. |

The product catalogue is stored locally in a JSON file, while the pincode API is used to retrieve location information.

## Testing

The project uses Vitest and React Testing Library for testing.

To run the test suite:

```bash
npm test
```

Tests help verify application functionality and ensure that important components and features work as expected.

## Deployment

The project is configured for automatic deployment using GitHub Actions.

The workflow is located at:

```text
.github/workflows/deploy.yml
```

Whenever changes are pushed to the `main` branch, GitHub Actions automatically:

1. Runs the project tests.
2. Builds the application.
3. Deploys the production build to GitHub Pages.

To enable deployment, open your repository settings:

**Settings → Pages → Build and deployment → Source → GitHub Actions**

## Promotional Codes

The following promo codes are available during checkout:

| Promo Code | Discount |
|---|---|
| `VOLTIX10` | 10% off |
| `WELCOME500` | ₹500 off on orders above ₹5,000 |
| `FREESHIP` | Free shipping |

### Shipping Charges

- Orders above ₹1,999 qualify for free shipping.
- Orders below ₹1,999 have a shipping charge of ₹99.

## Adding a New Product

Products can be added directly through the JSON catalogue.

1. Add the product image to `public/images`.
2. Open `public/api/products.json`.
3. Copy an existing product object.
4. Update its ID, name, price, stock, and other product details.
5. Add the image filename to the product's `images` array.
6. Save the file.

The new product will automatically become available in the product catalogue.

## Contributing

Contributions and suggestions are welcome!

If you would like to improve Voltix or add something new, you can contribute by following these steps:

1. Fork this repository.
2. Create a new branch for your changes.
3. Make your changes while following the existing project structure and coding style.
4. Test your changes to ensure everything works correctly.
5. Commit and push your changes.
6. Open a Pull Request explaining what you changed and why.

Please keep contributions relevant to the project and avoid introducing unnecessary dependencies or breaking existing functionality.

You can also report bugs, suggest new features, or share ideas through GitHub Issues.

## Important Note

Voltix is a college project developed for educational purposes. It is not a real e-commerce store.

There is no dedicated backend or real payment gateway. User accounts, cart items, wishlists, and orders are stored in the browser using `localStorage`.

The only external information request made by the application is the pincode lookup, which sends the entered pincode to the India Post Pincode API.

Clearing browser data or localStorage will remove the information saved by the application.

---

**Built with React as part of the Front End Engineering course at Chitkara University.**
