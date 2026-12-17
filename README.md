# Paradise Nursery Shopping Application (`e-plantShopping`)

A React and Redux Toolkit e-commerce front-end application for **Paradise Nursery**, an online houseplant store.

## Features
- **Landing Page**: Welcome banner with background greenhouse imagery, company mission (`AboutUs`), and a **Get Started** button to enter the store.
- **Product Listing**: Displays houseplants grouped into categories (*Air Purifying Plants*, *Aromatic Fragrant Plants*, *Insect Repellent Plants*, *Medicinal Plants*, and *Low Maintenance Plants*), with thumbnails, descriptions, prices, and **Add to Cart** buttons that disable once added.
- **Navigation Bar**: Persistent navbar across Product Listing and Cart views with links to **Home**, **Plants**, and **Cart** plus a live dynamic item counter on the cart icon.
- **Shopping Cart**: Powered by Redux (`CartSlice`), supporting item subtotal calculation, total cart amount, increment (`+`), decrement (`-`, removing at 0), delete item, **Continue Shopping**, and **Checkout** ("Coming Soon").
