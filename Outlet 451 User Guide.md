# Outlet 451 User Guide

For customers, floor staff, kitchen, chefs, owners and admins.

## 1. What the system does

Outlet 451 has two parts:

- **Customer ordering** at the home page: browse the menu, order, pay and earn points.
- **Staff screens** at `/staff`: hosting, table service, the kitchen, inventory, finance, payroll and analytics. Each staff member sees only the tabs for their role.

Screens refresh themselves every 8 seconds on the Host, Floor, Kitchen and Chef tabs (not while you are typing in a box).

## 2. Signing in

- **Customers:** open the home page and choose Register or Sign in.
- **Staff:** open `/staff` and sign in with a staff account.
- **First admin:** the email and password set in `ADMIN_EMAIL` and `ADMIN_PASSWORD` when the app was deployed. Change that password after your first login.
- **Creating staff logins (admin or owner):** Employees tab, then Create staff login. Enter a name, email and password of 8 or more characters, choose a role, and click Create.

The free Render plan puts the site to sleep after 15 minutes of no traffic, so the first page load after a quiet spell can take about a minute.

## 3. Roles and their tabs

| Role | Tabs |
| --- | --- |
| Host | Host |
| Waiter | Floor |
| Cashier | Floor (payments only) |
| Kitchen | Kitchen |
| Chef | Kitchen, Chef |
| Owner | Owner, Finance, Analytics, Employees, Menu |
| Admin | All tabs |

## 4. Customers: ordering online

1. Register or sign in.
2. Press **Add** on menu items. Use + and - in the cart to change quantities.
3. Choose a payment method: cash, card (enter a card token) or bKash (enter the transaction ID).
4. To use points, type how many in **Points to redeem**. One point is worth $0.05, and you earn one point for every $1 you pay.
5. Press **Checkout**. Tax of 5% is added.

**Changing your mind:** under My orders, an order can be edited or cancelled for 5 minutes after it is placed, as long as it is still in the Placed status. Press **Edit**, change the cart, then **Save changes**. Press **Cancel** to cancel. Stock and points are restored. Each order has a **Receipt** link you can print.

## 5. Host tab: tables and reservations

Table cards use colour: **green** is free, **amber** has an upcoming booking, **red** is occupied.

- **Seat guests:** type the party name on a free table and press **Seat guests**. This opens the first tab.
- **Change seats:** enter a number and press **Set seats**.
- **Add a table:** enter a label and seat count under Add table, then press **Add**.
- **Book a table:** choose the table, enter a name, party size and date/time, then press **Book**. The party must fit the table's seat count. A table cannot be booked again within 90 minutes of an existing booking.
- **Cancel a booking:** press **Cancel** next to it.
- Seating a table within 90 minutes of its booking marks that booking as seated.

The system starts with 10 two-seat tables (T1 to T10) and 3 fifteen-seat tables (L1 to L3).

## 6. Floor tab: waiters and cashiers

Open tabs are grouped by table, with one tab for each client.

- **Add item:** pick an item, set the quantity and press **Add item**. The item goes to the kitchen straight away.
- **Remove item:** press **x** on an item while it is still Waiting.
- **Add client tab:** use the box under the table to give another guest their own bill.
- **Pick up and deliver:** when an item turns green (Ready to pick), press **Pick up**, then **Deliver** when you reach the table.
- **Payment:** the payment row appears only when every item on the tab is Served. Choose Cash and type the amount tendered, or choose Card and type the approval code from the card terminal. Press **Take payment**. The change due is shown, with a **Print receipt** link.

Cards are taken on a separate terminal. The system records the approval code and does not charge the card itself.

## 7. Status colours

| Status | Colour | Meaning |
| --- | --- | --- |
| Waiting | Red | Needs attention from the kitchen |
| Cooking | Amber | In progress |
| Ready to pick | Green | Go and collect it |
| On the way | Teal | Being delivered |
| Served | Blue | Done and calm |

## 8. Kitchen tab

Items are grouped by table, in the order they should be cooked.

- Press **Start** to begin cooking an item, then **Ready** when it is done. Waiters take it from there.
- Courses run in order: starters, then drinks, then mains, then desserts. An item shows *Waiting for earlier course* until every earlier course at that table has been served.
- A purple **RUSH** badge means the chef has pushed the item up the queue.
- Starting an item uses up its ingredients. If stock is short, you see "Not enough ... in stock" and the item stays Waiting.
- Online orders appear at the bottom. Kitchen staff press **Next** to move each one along (placed, preparing, ready, completed).

## 9. Chef tab

- **Priority board:** the live queue. Press **Rush** to push an item ahead, or **Unrush** to undo it.
- **Ingredients:** the list with a red *low* flag when stock is at or under its reorder level. Add ingredients with a name, unit, stock and reorder level.
- **Recipe:** pick a menu item, an ingredient and the quantity used per portion, then **Save**. Enter 0 to remove an ingredient from a recipe. Items with no recipe do not use stock.

## 10. Owner tabs

**Owner**

- **Procurement:** choose an ingredient, enter the quantity, total cost and supplier, then press **Receive stock**. Stock goes up and the cost is booked as an expense.
- **Rent, lease and subscriptions:** add each monthly cost, then press **Post month to expenses**. Each cost is booked once per month, so pressing it twice does not double-count.
- **Audit log:** a record of orders, paid tabs and purchases.

**Finance**

- Pick a date range and press Income statement, Cash flow, Balance sheet or Daily. Press **Print** to print the result.
- **Record expense:** enter a category, amount and note. To clear sales tax owed, record an expense with the category `tax_remittance`.
- These statements are simplified. They do not value inventory and are not a replacement for an accountant's books.

**Analytics:** daily sales for the last 14 days, sales by course and by table, top items, average prep and delivery times, and payroll by month.

**Employees:** add an employee with a name, position, monthly salary and tax rate (default 10%). Choose a month and press **Run payroll**. Anyone already paid for that month is skipped.

**Menu:** upload a CSV with the columns `name,category,description,price,discount_pct,stock` to add or update items, or edit an item's price and discount percentage and press **Save**.

## 11. A table's journey

1. Host seats the party (or the booking is made earlier).
2. Waiter adds items to each guest's tab.
3. Kitchen starts and finishes items, course by course. The chef rushes anything urgent.
4. Waiter picks up and delivers each item.
5. When everything is served, the cashier or waiter takes payment and prints the receipt.
6. The table becomes free again once all its tabs are paid.

## 12. Common messages

| Message | What to do |
| --- | --- |
| Earlier course is still in progress | Serve the earlier course first |
| Not enough ... in stock | Receive stock in Owner, or fix the recipe |
| All items must be served before payment | Deliver the remaining items |
| Table already occupied | Add a client tab on the Floor tab instead |
| Table already booked around that time | Choose another table or time |
| Edit window closed | The 5 minutes have passed, so the order can no longer be changed |
| Forbidden | Your role does not allow that action |

## 13. Known limits

- Online card and bKash payments are placeholders. They are not checked with a real payment provider yet.
- Audit tickets are stored in the app and are not emailed.
- No ingredients or recipes are provided to start with. The chef enters them.
- Reservation times are stored exactly as typed, with no time-zone conversion.
- On the free Render plan the database expires after 30 days and has no backups.
