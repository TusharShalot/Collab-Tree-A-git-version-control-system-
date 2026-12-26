# CollabTree – Version Control & Collaboration Platform

CollabTree is a GitHub-inspired repository management and version control project built using the MERN stack and AWS S3. It demonstrates custom command-line operations for staging files, creating commit snapshots, uploading versions to cloud storage and restoring previous versions.

## Key Features

- User registration and login with bcrypt password hashing and JWT generation
- Repository management APIs and dashboard
- Client-side repository search
- User profile and sample contribution heatmap
- Custom Git-inspired CLI: init, add, commit, push, pull and revert
- AWS S3 commit storage and file upload APIs
- Temporary file access using pre-signed URLs
- Basic Socket.IO room integration

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, CSS, Primer React |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Cloud storage | AWS S3 |
| Authentication | JWT, bcrypt |
| CLI | Yargs, Node.js File System, UUID |
| File uploads | Multer |
| API communication | Axios, Fetch API |
| State and navigation | Context API, React Router DOM |
| Real-time communication | Socket.IO |

## System Architecture

```text
User / Developer
       |
       +-- React frontend --> Express REST APIs --> MongoDB
       |                            |
       |                            +--> AWS S3 (file uploads)
       |
       +-- Custom CLI --> Local file system <--> AWS S3 (commits)
```

MongoDB stores user and repository metadata. AWS S3 stores uploaded files and commit snapshots. The CLI and web repository records are not yet fully integrated.

## Project Structure

```text
CollabTree/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── authContext.jsx
│   │   ├── Routes.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── index.js
│   └── package.json
└── README.md
```

## Version Control Workflow

```text
Working directory --add--> Staging area --commit--> Local commits
                                                        |
                                                   push / pull
                                                        |
                                                      AWS S3

Local commit --revert--> Restored files
```

Each commit uses a UUID and contains staged files and metadata such as a commit message and timestamp. This is a simplified snapshot-based system, not the full Git object model.

## Frontend Modules

| Page | Function |
|---|---|
| Login | Collects credentials and handles login responses |
| Signup | Collects registration details |
| Dashboard | Displays repositories and supports client-side searching |
| Profile | Displays user information, sample activity and logout |

## Installation and Setup

### Prerequisites

Node.js, npm, MongoDB, and an AWS account with an appropriately configured S3 bucket.

### 1. Download the project

Download or clone this repository and open its root directory.

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create `backend/.env` with your own configuration:

```dotenv
MONGODB_URI=your_mongodb_connection_string
MongoDB_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
AWS_REGION=your_aws_region
AWS_BUCKET_NAME=your_bucket_name
S3_BUCKET=your_bucket_name
PORT=3000
```

The current source uses inconsistent MongoDB and bucket variable names, so both variants are shown. Configure AWS credentials securely using the AWS SDK credential provider chain (for example, environment variables or an IAM role). Never publish credentials or private keys.

### 4. Start the backend

```bash
node index.js start
```

### 5. Start the frontend

From the project root in a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite (typically `http://localhost:5173`). Ensure frontend API URLs use the actual backend port and match the backend routes. The current source contains configuration inconsistencies; setup has not been runtime-tested.

## CLI Usage

Run these commands from the backend directory. The example assumes `app.js` exists in the working directory.

```bash
node index.js init
node index.js add app.js
node index.js commit "Initial commit"
node index.js push
node index.js pull
node index.js revert <commitID>
```

Replace `<commitID>` with an actual commit UUID. Restore operations can overwrite local files; back up your work first.

| Command | Purpose |
|---|---|
| init | Initialize local repository storage |
| add | Copy a file to the staging area |
| commit | Save staged files as a version snapshot |
| push | Upload local commits to S3 |
| pull | Download remote commits |
| revert | Restore files from a saved commit |

## Security and Project Status

The project demonstrates password hashing, JWT generation and pre-signed S3 URLs. Complete backend token verification and repository-specific authorization are not yet implemented. Before publishing, remove hardcoded credentials, rotate exposed keys and exclude `.env`, private keys, `node_modules`, `.git` and local commit data from the upload.

## Future Enhancements

- Complete JWT verification and access control
- Repository creation and commit history interfaces
- Branching, merging and conflict resolution
- Pull requests and issue management
- Repository-specific cloud storage isolation
- Real-time collaboration and actual contribution tracking
- Automated testing and improved error handling

## Learning Outcomes

MERN stack development, REST APIs, React component architecture, MongoDB, AWS cloud storage, authentication concepts, CLI development, Node.js file handling and version control architecture.

## Developer

**Tushar Shalot** — MCA | Software Developer

GitHub: [TusharShalot](https://github.com/TusharShalot)

---

**CollabTree — Track Changes. Manage Repositories. Collaborate Better.**
