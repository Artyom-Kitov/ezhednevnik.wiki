# Installation and Setup

## Prerequisites
- Java 17 or higher
- Gradle
- Node.js latest version
- Docker

## Steps
1. Clone the repository:
```sh
git clone https://github.com/Artyom-Kitov/ezhednevnik.git
cd ezhednevnik
```
2. Start the database:
```sh
cd docker/app
docker compose up -d
cd ../..
```
3. Since frontend and backend don't have Dockerfile yet, you have to start them manually. Start the backend:
```sh
cd backend
./gradlew bootRun
cd ..
```
4. Start the frontend:
```sh
cd frontend
npm start
cd ..
```
5. View the site: http://localhost:3000/