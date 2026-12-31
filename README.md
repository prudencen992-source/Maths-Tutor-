# Maths Tutor

Maths Tutor is a full-stack mathematics learning application for South African learners, teachers, and parents. It provides a browser-based maths solver, stores submitted problems in MongoDB, displays step-by-step solutions, offers a South African CAPS curriculum browser, and records problem history.

The project is a monorepo with a React frontend and a Spring Boot backend.

## Features

### Maths solver

- Enter expressions and equations in text.
- Solve:
  - Arithmetic expressions
  - Linear equations
  - Quadratic equations
  - Percentages
  - Trigonometric functions
  - LCM and HCF/GCD
  - Simple interest
- Receive an answer, the detected topic and method, and generated solution steps.
- Select a grade and topic when submitting a problem.
- View cached answers when the same normalised problem is solved again.

### Image problem submission

- Upload an image containing a maths problem.
- Extract text through Tesseract OCR when OCR is enabled.
- Automatically submit the extracted text to the maths solver.

OCR is disabled by default. An uploaded image will not be solved unless Tesseract and OCR support are configured.

### Problem history

- Problems submitted through the API or frontend are stored in MongoDB.
- Browse submitted problems from newest to oldest.
- Filter problem records through the API by grade or topic.
- Delete individual history entries.

### CAPS curriculum

- Browse seeded curriculum topics for Grades 7 to 12.
- Filter topics by grade.
- Expand each topic to see its description, subtopics, and CAPS reference.
- The backend seeds 13 starter topics only when the curriculum collection is empty.

### REST API

- Create, read, update, and delete users.
- Create and retrieve problem records.
- Solve text and image problems.
- Search problem text.
- Find similar submitted problems using Jaccard keyword-overlap scoring.
- Browse and search seeded curriculum entries.

## Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | React 18, Vite 5, React Router 6, Axios |
| Backend | Java 21, Spring Boot 3.3, Spring Web, Spring Data MongoDB |
| Database | MongoDB |
| Maths | exp4j, Apache Commons Math |
| OCR | Tesseract CLI |
| Container support | Docker Compose with MongoDB |
| CI | GitHub Actions |

## Project Structure

```text
Maths Tutor/
|-- backend/
|   |-- src/main/java/com/mathsmate/
|   |   |-- config/             # CORS, MongoDB config, global errors, CAPS seed data
|   |   |-- controllers/        # Problems, users, and curriculum REST endpoints
|   |   |-- dto/                # Request and solution response models
|   |   |-- models/             # MongoDB documents
|   |   |-- repositories/       # Spring Data MongoDB repositories
|   |   |-- services/           # Solving, OCR, cache, and similarity logic
|   |   `-- utils/              # Text normalisation and number formatting
|   `-- src/main/resources/
|       |-- application.properties
|       `-- tessdata/            # Bundled Tesseract language data
|-- frontend/
|   |-- src/
|   |   |-- api/                # Axios API client
|   |   |-- components/         # Solver, history, curriculum, and navigation UI
|   |   `-- App.jsx             # Routes and page layout
|   `-- package.json
|-- docker-compose.yml
`-- .github/workflows/           # Backend and frontend CI workflows
```

## Prerequisites

Install the following for local development:

- Java 21
- Node.js 20 or newer
- npm
- MongoDB 7 or an accessible MongoDB Atlas cluster
- Tesseract OCR only when image solving is required

## Local Setup

### 1. Start MongoDB

Use a local MongoDB instance on the default port:

```text
mongodb://localhost:27017/mathsmate
```

Alternatively, set `MONGODB_URI` to a MongoDB Atlas or other MongoDB connection string.

### 2. Start the backend

On Windows, run:

```powershell
cd backend
$env:MONGODB_URI="mongodb://localhost:27017/mathsmate"
.\mvnw.cmd spring-boot:run
```

On macOS or Linux, run:

```bash
cd backend
export MONGODB_URI="mongodb://localhost:27017/mathsmate"
./mvnw spring-boot:run
```

The backend starts on `http://localhost:8080`.

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend starts on `http://localhost:5173`.

The Vite development server proxies `/api` requests to `http://localhost:8080` by default. Set `VITE_PROXY_TARGET` if the backend runs on a different URL.

### Application URLs

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`
- Backend health: `http://localhost:8080/api/problems/health`
- Curriculum health: `http://localhost:8080/api/curriculum/health`
- User health: `http://localhost:8080/api/users/health`

## Configuration

Configuration is read from `backend/src/main/resources/application.properties` and environment variables.

| Setting | Environment variable | Default |
| --- | --- | --- |
| MongoDB connection | `MONGODB_URI` | `mongodb://localhost:27017/mathsmate` |
| Backend port | Spring `SERVER_PORT` | `8080` |
| Tesseract command | `OCR_TESSERACT_COMMAND` | `tesseract` |
| OCR enabled | `OCR_ENABLED` | `false` |
| Vite backend proxy | `VITE_PROXY_TARGET` | `http://localhost:8080` |

Environment variables can also be supplied as Spring relaxed-property names:

```properties
ocr.tesseract.command=tesseract
ocr.enabled=true
```

To enable OCR with environment variables:

```powershell
$env:OCR_ENABLED="true"
$env:OCR_TESSERACT_COMMAND="tesseract"
.\mvnw.cmd spring-boot:run
```

Tesseract must be installed and available on the system `PATH`, or `OCR_TESSERACT_COMMAND` must point to the executable.

## API Overview

### Problems

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/problems/health` | Check the problems controller |
| `GET` | `/api/problems` | List problems |
| `GET` | `/api/problems?topic=Algebra` | Filter by topic |
| `GET` | `/api/problems?grade=Grade%2010` | Filter by grade |
| `GET` | `/api/problems/{id}` | Get one problem |
| `POST` | `/api/problems/solve` | Solve a text problem |
| `POST` | `/api/problems/solve/image` | Upload and solve an image problem |
| `GET` | `/api/problems/search?q=quadratic` | Search stored problem text |
| `GET` | `/api/problems/similar?q=linear%20equation` | Find similar problem records |
| `DELETE` | `/api/problems/{id}` | Delete a problem |

Example text solution request:

```json
{
  "question": "2x + 3 = 7",
  "grade": "Grade 9",
  "topic": "Algebra"
}
```

Example response shape:

```json
{
  "answer": "x = 2",
  "steps": [
    "Given equation: 2x + 3 = 7",
    "Move variable terms to left, constants to right:",
    "2x = 7 - 3",
    "x = 2"
  ],
  "method": "linear equation",
  "topic": "Algebra",
  "fromCache": false
}
```

Example image upload:

```bash
curl -F "file=@problem.png" http://localhost:8080/api/problems/solve/image
```

### Users

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/users/health` | Check the users controller |
| `GET` | `/api/users` | List users |
| `GET` | `/api/users/{id}` | Get one user |
| `POST` | `/api/users` | Create a user |
| `PUT` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/{id}` | Delete a user |

### Curriculum

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/curriculum/health` | Check the curriculum controller |
| `GET` | `/api/curriculum` | List curriculum topics |
| `GET` | `/api/curriculum?grade=Grade%2010` | Filter by grade |
| `GET` | `/api/curriculum/{topic}` | Get a topic |
| `GET` | `/api/curriculum/search?q=algebra` | Search topics |

## Supported Solver Formats

| Problem type | Example |
| --- | --- |
| Arithmetic | `3 + 4 * (2 - 1)` |
| Linear equation | `2x + 3 = 7` |
| Quadratic equation | `x^2 - 5x + 6 = 0` |
| Percentage | `25% of 200` |
| Trigonometry | `sin(30)`, `cos(45)`, `tan(45)` |
| LCM | `LCM of 12 and 18` |
| HCF/GCD | `HCF of 12 and 18` |
| Simple interest | `principal=1000, rate=5, time=3` |

Text is normalised before solving, including spaces, minus signs, square/cubed wording, written arithmetic operators, percentages, and `pi`.

## How It Works

1. The React frontend sends a text or image request to the Spring Boot API.
2. For text requests, `TextPreprocessor` normalises the problem.
3. `SolutionService` detects the problem type and selects the appropriate solver.
4. The resulting answer and steps are returned in `SolutionResponse`.
5. The original problem is stored in MongoDB for history and similarity search.
6. Normalised answers are kept in an in-process cache for faster repeated solves.
7. Similarity search compares token sets using Jaccard overlap rather than vector embeddings.
8. `CurriculumDataLoader` seeds starter CAPS entries on the first backend start if the collection is empty.

## Build and Test

### Backend

```bash
cd backend
./mvnw clean compile
./mvnw test
```

On Windows:

```powershell
cd backend
.\mvnw.cmd clean compile
.\mvnw.cmd test
```

### Frontend

```bash
cd frontend
npm install
npm run build
```

The production frontend bundle is written to `frontend/dist`.

## CI

GitHub Actions runs two path-filtered workflows:

- `backend-ci.yml` builds and tests backend changes with Java 17.
- `frontend-ci.yml` installs frontend dependencies and creates a production build with Node.js 20.

The backend project itself declares Java 21, so Java 21 is recommended for local development and Maven builds.

## Docker Compose

`docker-compose.yml` defines MongoDB and frontend services and is configured to start the backend from `./backend`.

Docker Compose requires a backend Dockerfile at `backend/Dockerfile` before the backend and full-stack Compose startup can build successfully. The Dockerfile is not currently included in the repository.

With a backend image/Dockerfile available, the intended startup command is:

```bash
docker compose up --build
```

Then open `http://localhost:5173`.

## Current Limitations

- The solver recognises the problem types listed above; other natural-language maths questions may return an unknown-problem response.
- OCR depends on an external Tesseract executable and is disabled by default.
- The cache is held in application memory and is reset when the backend restarts.
- Similar problems are ranked with keyword overlap, not stored vector embeddings.
- The CAPS data is starter seed data and is not a complete curriculum database.
- The Docker Compose configuration currently needs the missing backend Dockerfile before it can build the full stack.

## Troubleshooting

### Frontend cannot reach the backend

- Confirm the backend is running on port `8080`.
- Confirm the Vite proxy target in `vite.config.js` or `VITE_PROXY_TARGET`.
- Open `http://localhost:8080/api/problems/health`.

### MongoDB connection fails

- Confirm the local MongoDB service is running.
- Check `MONGODB_URI`.
- For Atlas, verify the username, password, network access, and database name.

### OCR returns no text

- Set `ocr.enabled=true`.
- Install Tesseract and confirm `tesseract --version` works.
- Set `ocr.tesseract.command` or `OCR_TESSERACT_COMMAND` to the executable path.
- Use an image with clear, high-contrast text.

### Maven wrapper cannot run on Windows

Use `.\mvnw.cmd` from the `backend` directory instead of `./mvnw`.

## License

No license file is currently included. Add a license before distributing or publishing the project if reuse terms are required.
