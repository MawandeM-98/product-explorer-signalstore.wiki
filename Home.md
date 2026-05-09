📱 What the App Does
Secure Login – You must log in before seeing any products

Browse – Products displayed in a responsive grid layout

Search – Filter by title or category

Add Products – Click "Add Product" to contribute new items. Your username is automatically attached

View Details – Click "View Details" on any card to see full product information

Role-Based Views – Admin sees everything. Users only see hardcoded products and what they personally added

The app uses a fake database (db.json) for testing. Any products you add will appear immediately.

🖼️ Images
Product images are stored in src/images/:

Hardcoded products use image0.jpeg, image1.jpeg, image2.jpeg

New products added by Admin default to image3.jpeg

New products added by User default to image4.jpeg


```markdown
# Technical Notes & Assumptions

## Assumptions & Trade-offs

No real backend – I used JSON Server as a mock API. Data is stored in a local `db.json` file. In production, this would be replaced with a real database.

Password storage – Passwords are stored in plain text (`admin/admin`, `user/user`). This is only for local testing. A real app would use hashed passwords.

LocalStorage for sessions** – The app saves logged-in user info in localStorage so you stay logged in after refreshing. Fine for testing, not production-grade security.

Images – Images are stored locally in `src/images/`. In production, they would be hosted on a CDN.

No edit or delete – Users can only add products, not edit or delete. This keeps the test simple.

Role-based visibility – Hardcoded products (no `createdBy` field) appear for everyone. Admin-created products only appear for admin. User-created products appear for admin and that user.

Default images – Admin gets `image3.jpeg` when adding a product. User gets `image4.jpeg`. This makes it easy to see who added what.

## AI Usage Disclosure

**AI tool used:** Claude (Anthropic)

How I used it:
- Generating the initial Angular + SignalStore setup
- Creating the authentication flow (login page, auth store, auth guard)
- Writing the role-based product filtering logic
- Styling the UI with the deVere navy/teal colour scheme
- Debugging issues like duplicate product submissions and image path errors
- Fixing TypeScript errors related to the store and computed signals
- Helping with Store when I reached a pleateu

I also used ChatGPT to help me structure how to prompt efficiently and effectively on Claude when I struggled to articulate reasonably what my query was.

Human oversight:
- I reviewed every line of code before adding it
- I adjusted colours, layout, and copy to match deVere's brand
- I tested all features manually (login as admin, login as user, adding products, searching, viewing details)
- I fixed errors that the AI initially got wrong, including circular reference in `filteredProducts` and image fallback paths which kept showing a broken image

