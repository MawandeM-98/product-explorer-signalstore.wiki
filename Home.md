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

No real backend – I used JSON Server as a mock API. Data is stored in a local `db.json` file. In production, this would be replaced with a real database.

Password storage – Passwords are stored in plain text (`admin/admin`, `user/user`). This is only for local testing. A real app would use hashed passwords.

LocalStorage for sessions** – The app saves logged-in user info in localStorage so you stay logged in after refreshing. Fine for testing, not production-grade security.

Images – Images are stored locally in `src/images/`. In production, they would be hosted on a CDN.

No edit or delete – Users can only add products, not edit or delete. This keeps the test simple.

Role-based visibility – Hardcoded products (no `createdBy` field) appear for everyone. Admin-created products only appear for admin. User-created products appear for admin and that user.

Default images – Admin gets `image3.jpeg` when adding a product. User gets `image4.jpeg`. This makes it easy to see who added what.

##Assumptions SignalStore(State Management):
User sessions are simple – We assumed that storing the logged-in user in localStorage is sufficient for a demo. No complex token refresh or session expiry was needed.

State changes are predictable – We assumed that all state updates would come from user actions (search, add product, login, logout) and not from external real-time events like WebSockets.

Products array fits in memory – We assumed the product list would never grow so large that storing it entirely in the browser's memory becomes a performance issue.

Computed signals are efficient – We assumed that filtering products by search term and user role would not cause noticeable lag, even as the product list grows.

DB.JSON:
Data persistence is local – We assumed that storing data in a local db.json file is acceptable for testing. The tester runs the server on their own machine.

No concurrent users – We assumed only one person would be testing at a time. JSON Server does not handle multiple users writing to the same file well.

Simple data structure – We assumed that products and users could be stored in a single file with a simple array structure. No complex relationships or foreign keys were needed.

Plain text passwords are fine – We assumed that for a demo, storing passwords as plain text (admin/admin, user/user) is acceptable. A real app would never do this.

Tradeoffs:

SignalStore (State Management)
Learning curve is steeper than simple services – We chose SignalStore over basic Angular services with BehaviorSubjects. This means developers unfamiliar with SignalStore need time to learn it. But we accepted this because SignalStore provides better structure and built-in computed values.

No Redux DevTools time-travel debugging – Unlike classic NgRx Store, SignalStore does not have full Redux DevTools integration with time-travel debugging. This makes debugging complex state changes harder. But we accepted this because our app's state logic is straightforward.

Tied completely to Angular – SignalStore only works with Angular. If we ever wanted to migrate to another framework, we would have to rewrite all state management logic from scratch. But we accepted this because we knew this is an Angular-only project.

Manual error handling in async methods – SignalStore does not provide built-in error handling for async operations. We had to write our own try-catch logic and error state management. But we accepted this because it gave us full control over error messages.

Circular reference risk in computed signals – When writing computed signals that reference other computed signals, we had to be careful to avoid circular dependencies. We encountered this bug once and fixed it by extracting filteredProducts into a separate constant. But we accepted this as a minor inconvenience.

db.json (JSON Server)
Data disappears if db.json is deleted – Unlike a real database, JSON Server has no persistence beyond the local file. If the tester accidentally deletes db.json, all added products are lost. But we accepted this because for a test submission, permanent data storage is not required.

No real authentication on API endpoints – Anyone who knows the URL could theoretically access or modify the API endpoints. But since the server runs only on the tester's local machine, there is no external security risk. We accepted this for simplicity.

String IDs instead of numbers – JSON Server generates random string IDs like "CnlMrUwaPIA" for new products. This forced us to change our Product model from number to string throughout the entire codebase. We accepted this as a one-time refactor.

No data validation at API level – You could send an API request with an empty title or negative price directly to JSON Server, and it would accept it. But our Angular form validation prevents bad data from being sent, so we accepted this trade-off.

Tester must run a second terminal – Unlike a fully integrated backend, JSON Server requires the tester to open a separate terminal and run npx json-server --watch db.json --port 3000. This adds one extra setup step. But we accepted this because it is clearly documented in the README.

No support for concurrent users – JSON Server does not handle multiple people writing to the same file at the same time. But since this is a local test for one person, we accepted this limitation.

Port 3000 conflicts are common – Sometimes port 3000 is already in use by another application. The tester may need to kill the existing process or switch to a different port. We documented this in the README and accepted it as a minor inconvenience.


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

