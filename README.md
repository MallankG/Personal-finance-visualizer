# Personal Finance Visualizer

A web app to track your spending, set monthly budgets and see where your money goes in simple charts.

**[Live site](https://personal-finance-visualizer-seven-lemon.vercel.app)**

![The dashboard before any transactions are added: total expenses, top category, monthly chart and category chart](docs/images/dashboard.png)

## What it does

- **Dashboard:** total expenses, top spending categories and recent transactions at a glance.
- **Monthly expenses chart:** a bar chart of how much you spent each month.
- **Expenses by category:** a pie chart that splits your spending by category.
- **Budget vs actual:** a side-by-side bar chart of what you planned to spend and what you really spent in each category.
- **Transactions:** add, edit and delete transactions. Sort, search and filter the list.
- **Budgets:** set a budget for each category and see if you are over or under.
- **Categories:** create and edit categories, each with its own color and icon.
- Light and dark mode, and a layout that works on phones and desktops.

## Tech stack

- **Next.js 15** (App Router) with **TypeScript**
- **Server Actions** (functions that run on the server but are called like normal functions from the page) for all reads and writes
- **MongoDB** (official Node.js driver) for data
- **Zod** to check form input on the server
- **Recharts** for charts, **TanStack Table** for the transactions table
- **Tailwind CSS** and shadcn/ui components

## Run it locally

You need Node.js and a MongoDB database (local or MongoDB Atlas).

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file with your MongoDB connection string:
   ```
   MONGODB_URI=<your MongoDB connection string>
   ```
   If `MONGODB_URI` is not set, the app tries `mongodb://localhost:27017/finance-visualizer`.
3. Start the dev server:
   ```bash
   npm run dev
   ```
4. Open http://localhost:3000.

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Project structure

```
app/
  page.tsx                Dashboard
  transactions/           List, new and edit pages
  budgets/                Budgets page
  categories/             List, new and edit pages
  actions/                Server Actions for transactions, budgets and categories
components/
  charts/                 Monthly, category and budget comparison charts
  transactions/           Transaction form and table
  budgets/                Budget form and table
  categories/             Category form and grid
  ui/                     shadcn/ui building blocks
lib/db/
  mongodb.ts              Shared MongoDB client
  models.ts               Types for transactions, categories and budgets
```

## Why

Most people do not know where their money goes each month. Bank apps show a long list of payments but not the big picture. I wanted one place where I can log spending, set a budget per category and see in a chart, right away, if I am on track.

## What I learned

- Using Next.js Server Actions for create, update and delete, and `revalidatePath` to refresh pages after a change.
- Writing MongoDB aggregation pipelines (step-by-step queries that group and sum data) to build monthly totals and budget vs actual numbers.
- Reusing one MongoDB connection in development so hot reload does not open a new connection each time.
- Validating form data on the server with Zod before it reaches the database.
- Building sortable, filterable tables with TanStack Table and charts with Recharts.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
