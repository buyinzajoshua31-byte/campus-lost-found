BUYINZA JOSHUA MUTEBI
25/BIT/BU/R/0017
https://campus-lost-found-4yt7.onrender.com


# Campus Lost & Found System

A web application for recording, searching and claiming lost and found items on campus. It has a browser front end, a Node.js/Express back end and a MongoDB database, and supports full CRUD (Create, Read, Update, Delete) on every collection.

- **Student:** YOUR FULL NAME
- **Registration number:** YOUR REG NO
- **Course / Unit:** YOUR COURSE
- **Live project:** PASTE YOUR RENDER LINK HERE (e.g. https://campus-lost-found.onrender.com)
- **Repository:** https://github.com/buyinzajoshua31-byte/campus-lost-found

> The live site runs on a free hosting plan that sleeps when idle. The first visit after a quiet period can take up to a minute to load.

---

## 1. Problem

On campus, lost items such as ID cards, phones, laptops and bags are mostly announced through WhatsApp groups, church announcements or word of mouth. Reports get buried under new messages, nobody can search them, and there is no record of who claimed what. Many items are never returned.

## 2. Solution

A central, searchable system that:

- keeps one record of every lost or found item
- records the campus location where each item was found
- records ownership claims and whether they were approved, rejected or are still pending
- reports on items by status

**Why MongoDB:** items have different attributes (a phone has an IMEI, an ID card has a registration number, a laptop has a serial number). MongoDB's flexible document model stores these differences without empty columns or schema changes.

## 3. Technology

| Layer | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript (`public/index.html`) |
| Back end | Node.js and Express (`server.js`) |
| Database | MongoDB (MongoDB Atlas in the cloud, MongoDB Community locally) |
| Driver | Official `mongodb` Node.js driver |
| Hosting | Render (app), MongoDB Atlas (database), GitHub (code) |

## 4. Database design

Database name: `campus_lost_found`

| Collection | Purpose | Fields |
|---|---|---|
| `users` | People who report or claim items | `_id`, `name`, `email`, `role`, `phone` |
| `locations` | Campus places where items are found | `_id`, `name`, `building`, `description` |
| `items` | Lost or found items | `_id`, `title`, `category`, `description`, `status`, `dateReported`, `reportedBy`, `locationId` |
| `claims` | A user's claim on an item | `_id`, `itemId`, `claimantId`, `status`, `claimDate`, `proof` |

### Relationships

Relationships are made by storing the `_id` of one document inside another.

- One user reports many items: `items.reportedBy` refers to `users._id`
- One location has many items: `items.locationId` refers to `locations._id`
- One item can have many claims: `claims.itemId` refers to `items._id`
- One user can make many claims: `claims.claimantId` refers to `users._id`

### Example document (items)

```js
{
  _id: 1,
  title: "Samsung Galaxy A14",
  category: "phone",
  description: "Black, cracked corner",
  status: "found",
  dateReported: ISODate("2026-10-01"),
  reportedBy: 4,
  locationId: 1
}
```

## 5. Features

- Four tabs: users, locations, items and claims
- **Create:** add a record with the form
- **Read:** view every record in a table, and search the current table by keyword
- **Update:** click Edit, change the values, then Save changes
- **Delete:** click Delete, then click again to confirm
- **Report:** a count of items by status, shown at the bottom of the page

## 6. How CRUD works

| Action | Page button | HTTP request | MongoDB command |
|---|---|---|---|
| Create | Add | `POST /api/:collection` | `insertOne` |
| Read | Table / Search | `GET /api/:collection` | `find` |
| Update | Edit, then Save changes | `PUT /api/:collection/:id` | `updateOne` with `$set` |
| Delete | Delete | `DELETE /api/:collection/:id` | `deleteOne` |
| Report | (automatic) | `GET /api/report/status` | `aggregate` with `$group` |

The browser never talks to MongoDB directly. It sends requests to the Express server, and the server runs the MongoDB commands.

## 7. Project structure

```
campus-lost-found/
├── server.js        Back end: Express server and CRUD routes
├── seed.js          Loads the sample data (5 documents per collection)
├── package.json     Project details and dependencies
├── .gitignore       Files Git should not upload
├── README.md        This file
└── public/
    └── index.html   Front end
```

## 8. Run it on your own computer

**Requirements:** Node.js, and MongoDB running locally (or a MongoDB Atlas connection string).

1. Download or clone the project and open a terminal in the project folder.
2. Install the dependencies:
   ```
   npm install
   ```
3. (Optional) Use a cloud database by setting the connection string. In PowerShell:
   ```
   $env:MONGODB_URI="your-connection-string"
   ```
   If this is not set, the app uses `mongodb://127.0.0.1:27017`.
4. Load the sample data:
   ```
   npm run seed
   ```
5. Start the server:
   ```
   npm start
   ```
6. Open `http://localhost:3000` in a browser.

## 9. Deployment

- **Database:** MongoDB Atlas free cluster. The sample data was loaded with `npm run seed`.
- **App:** Render web service connected to this GitHub repository.
  - Build command: `npm install`
  - Start command: `npm start`
  - Environment variable: `MONGODB_URI` holds the Atlas connection string. The connection string and password are **not** stored in this repository.

## 10. Sample MongoDB queries

These were used in the mid-semester work and match what the application does.

```js
// All unclaimed (found) items
db.items.find({ status: "found" })

// Search by category
db.items.find({ category: "phone" })

// Count items by status
db.items.aggregate([{ $group: { _id: "$status", total: { $sum: 1 } } }])

// Approve a claim
db.claims.updateOne({ _id: 1 }, { $set: { status: "approved" } })

// Claims together with item details
db.claims.aggregate([
  { $lookup: { from: "items", localField: "itemId", foreignField: "_id", as: "item" } },
  { $unwind: "$item" },
  { $project: { "item.title": 1, status: 1, proof: 1 } }
])
```

## 11. Limitations and future improvements

- There is no login, so anyone with the link can add, edit or delete records. User accounts and roles would fix this.
- MongoDB does not enforce references, so the app does not check that a `locationId` or `reportedBy` value exists. Validation could be added.
- Searching and the report are basic. Filters by category, location and date could be added.
- Approving a claim does not automatically change the item's status. This could be linked.
- Photos of items are not supported.

## 12. Acknowledgement

Built as the MongoDB course project, extending the mid-semester Campus Lost & Found database with a working front end and back end.
