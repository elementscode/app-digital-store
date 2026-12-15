![Digital Store: The storefront with a cover, category, title and price for each product.](.github/digital-store.png)

# Digital Store

An open source digital store for a creator who sells templates and ebooks, with product pages, card checkout through Stripe, emailed download links and a sales dashboard. Use the digital store as it is, or ask an AI agent such as Claude Code for each change your business needs.

**[Run the digital store on your machine](https://elements.dev/apps/digital-store)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Storefront.** Shoppers see every product with its cover, category and price. A product page shows the description and the file type.
- **Guest checkout.** A shopper buys with an email address and a card on Stripe. No account is needed.
- **Download links.** After payment the buyer receives an email with a download link. The link works five times over 30 days.
- **Buyer library.** A buyer opens the library link from the email to see everything bought with that email address.
- **Sales dashboard.** The creator sees total revenue, sales, average sale, downloads and buyers, then each product's sales and each recent sale. The dashboard updates on every open page when a sale arrives.
- **Product uploads.** The creator uploads a product with a title, a description, a price, a cover image and the file to sell. The creator can also resend a buyer's download email with a fresh link.

## Elements

You continue building the digital store with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This digital store is built with these parts of Elements:

- **Sign-in and sessions.** The creator signs in to reach the sales dashboard and the product uploads. Shoppers and buyers need no account.
- **Channels.** A channel tells every open dashboard to refresh when a sale arrives or the creator resends an email.
- **Email.** The download email carries the download link and the library link.
- **RPC functions.** The browser calls server functions directly, such as the function that loads the sales dashboard and the function that resends a download email.
- **File uploads.** The creator uploads a cover image and the product file together in one form.
- **Migrations.** SQL files define the tables and the sample products and sales, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
