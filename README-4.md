# LUXORA — Luxury Shopping Website

A responsive luxury-shopping storefront created as a student capstone project using HTML, CSS, and vanilla JavaScript.

## Features

- Editorial homepage with premium black, ivory, and gold styling
- Responsive product catalogue with category filters, search, and sorting
- Product detail modal
- Shopping bag with quantity controls and subtotal calculation
- Wishlist with browser persistence
- Demo checkout and order confirmation (no real payments or orders)
- Newsletter form demonstration (no email is sent)
- Responsive mobile navigation
- `localStorage` persistence for bag and wishlist

## Run locally on Windows

### Option A: easiest
1. Download and extract `luxora-capstone.zip`.
2. Open the extracted `luxora-capstone` folder.
3. Double-click `index.html` to open it in your browser.

### Option B: Visual Studio Code
1. Install Visual Studio Code from https://code.visualstudio.com/.
2. Open VS Code, choose **File → Open Folder**, and select `luxora-capstone`.
3. In Extensions, install **Live Server** by Ritwick Dey.
4. Right-click `index.html` and select **Open with Live Server**.

No Node.js or build tools are required.

## Publish on GitHub

1. Sign in at https://github.com/ and create a new repository named `luxora-luxury-store`.
2. Keep it **Public** if your course requires a public project link. Do not upload private information.
3. On the repository page, choose **Add file → Upload files**.
4. Upload `index.html`, `style.css`, `script.js`, and `README.md` (or drag in the contents of this folder).
5. Commit the changes.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main` and folder `/(root)`, then save.
9. Wait a few minutes and revisit the Pages section for your published website URL.

## Project structure

```text
luxora-capstone/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Important notes

- Product information is sample/demo data and can be edited in `script.js`.
- Product photography and Google Fonts load from external services, so an internet connection is needed for those assets.
- Prices are displayed in Indian rupees for demonstration.
- Checkout is not connected to a payment gateway or order backend.
- The project uses `localStorage`; cart and wishlist are saved only in the current browser on the current device.

## Suggested capstone report topics

1. Abstract and problem statement
2. Objectives and scope
3. Requirements (functional and non-functional)
4. UI design and responsive layout
5. Product filtering and state management
6. Cart/wishlist persistence with localStorage
7. Testing and screenshots
8. Limitations and future scope (authentication, database, admin dashboard, secure payment integration)

## Author details

Add your name, course, university, semester, and faculty details here before submission.
