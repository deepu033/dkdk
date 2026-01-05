# College Event Management Platform

A centralized digital platform for managing college events end-to-end. This platform ensures transparency in fund collection and usage, simplifies event discovery, enables online stall booking, assists in sponsor management, and controls crowd entry using QR-based passes.

## Problem Statement

Many colleges manage events manually or using scattered tools like spreadsheets, WhatsApp groups, and paper records. This leads to:
- Lack of transparency in fund management
- Poor coordination between teams
- Inefficient fund tracking
- Offline stall booking causing confusion
- Difficult crowd management with physical passes
- No real-time entry tracking

## Solution

This platform provides:
- **Event Management**: Create, manage, and discover college events
- **Fund Transparency**: Track all fund sources and collections with complete transparency
- **Expense Tracking**: Request, approve, and track expenses with full audit trail
- **Sponsor Management**: Manage sponsors efficiently with status tracking
- **Online Stall Booking**: View availability and book stalls seamlessly
- **QR Pass System**: Generate and verify QR-based passes for real-time crowd management

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- QR Code generation

### Frontend
- React
- React Router
- Tailwind CSS
- Axios
- QR Code React

## Project Structure

```
college-event-platform/
│
├── frontend/        (React + Tailwind)
│   ├── src/
│   │   ├── components/
│   │   │   └── Navbar.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── EventDetail.jsx
│   │   │   ├── Funds.jsx
│   │   │   ├── Expenses.jsx
│   │   │   ├── Sponsors.jsx
│   │   │   └── CrowdManagement.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/         (Node + Express)
│   ├── controllers/
│   │   ├── eventController.js
│   │   ├── fundController.js
│   │   ├── expenseController.js
│   │   ├── sponsorController.js
│   │   └── crowdController.js
│   ├── routes/
│   │   ├── events.js
│   │   ├── funds.js
│   │   ├── expenses.js
│   │   ├── sponsors.js
│   │   └── crowd.js
│   ├── models/
│   │   ├── Event.js
│   │   ├── Fund.js
│   │   ├── Expense.js
│   │   ├── Sponsor.js
│   │   └── Pass.js
│   ├── database/
│   │   └── db.js
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/college-events
JWT_SECRET=your-secret-key-here
```

4. Start the backend server:
```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the frontend directory (optional):
```env
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Events
- `GET /api/events` - Get all events
- `GET /api/events/:id` - Get event by ID
- `POST /api/events` - Create event
- `PUT /api/events/:id` - Update event
- `DELETE /api/events/:id` - Delete event
- `GET /api/events/:id/stalls` - Get available stalls
- `POST /api/events/:id/stalls/book` - Book a stall

### Funds
- `GET /api/funds` - Get all funds
- `GET /api/funds/event/:eventId` - Get funds by event
- `GET /api/funds/event/:eventId/summary` - Get fund summary
- `POST /api/funds` - Create fund entry
- `PUT /api/funds/:id` - Update fund entry
- `DELETE /api/funds/:id` - Delete fund entry

### Expenses
- `GET /api/expenses` - Get all expenses
- `GET /api/expenses/event/:eventId` - Get expenses by event
- `GET /api/expenses/event/:eventId/summary` - Get expense summary
- `POST /api/expenses` - Create expense
- `PUT /api/expenses/:id` - Update expense
- `POST /api/expenses/:id/approve` - Approve expense
- `POST /api/expenses/:id/reject` - Reject expense
- `DELETE /api/expenses/:id` - Delete expense

### Sponsors
- `GET /api/sponsors` - Get all sponsors
- `GET /api/sponsors/event/:eventId` - Get sponsors by event
- `GET /api/sponsors/:id` - Get sponsor by ID
- `POST /api/sponsors` - Create sponsor
- `PUT /api/sponsors/:id` - Update sponsor
- `POST /api/sponsors/:id/status` - Update sponsor status
- `DELETE /api/sponsors/:id` - Delete sponsor

### Crowd Management
- `POST /api/crowd/generate` - Generate QR pass
- `POST /api/crowd/verify` - Verify pass
- `GET /api/crowd/event/:eventId` - Get passes by event
- `GET /api/crowd/event/:eventId/stats` - Get pass statistics
- `POST /api/crowd/:id/revoke` - Revoke pass

## Features

### 1. Event Management
- Create and manage events
- View event details, dates, and locations
- Track event status (upcoming, ongoing, completed, cancelled)
- Add and manage stalls for events

### 2. Fund Management
- Track all fund sources (sponsors, ticket sales, donations, etc.)
- View fund summaries by event
- Complete transparency in financial records
- Track who received funds and when

### 3. Expense Management
- Request expenses with categories
- Approve/reject expenses with audit trail
- Track expense status (pending, approved, rejected)
- View expense summaries and totals

### 4. Sponsor Management
- Manage sponsor contacts and details
- Track sponsorship levels (Platinum, Gold, Silver, Bronze)
- Update sponsor status (pending, contacted, confirmed, rejected)
- View total sponsorship amounts

### 5. Stall Booking
- Add stalls to events with pricing
- View stall availability
- Book stalls online
- Track stall bookings and contact information

### 6. QR Pass System
- Generate QR codes for event passes
- Verify passes at entry points
- Track pass usage in real-time
- View pass statistics and usage rates
- Revoke passes if needed

## Usage

1. **Create Events**: Navigate to Events page and create new events
2. **Add Stalls**: Go to event details and add stalls with pricing
3. **Track Funds**: Add fund entries with source details
4. **Manage Expenses**: Request expenses and approve/reject them
5. **Manage Sponsors**: Add sponsors and track their status
6. **Generate Passes**: Create QR passes for attendees
7. **Verify Entry**: Scan QR codes to verify entry at events

## Development

### Adding New Features
1. Create model in `backend/models/`
2. Create controller in `backend/controllers/`
3. Create routes in `backend/routes/`
4. Add API calls in `frontend/src/services/api.js`
5. Create frontend components/pages as needed

### Database Models
- **Event**: Event details, stalls, status
- **Fund**: Fund entries with source tracking
- **Expense**: Expense requests with approval workflow
- **Sponsor**: Sponsor information and status
- **Pass**: QR pass data and usage tracking

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
"# dkdk" 
