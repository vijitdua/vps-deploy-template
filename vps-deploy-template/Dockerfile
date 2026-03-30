# Minimal all-purpose Dockerfile. 
# Replace this with your actual app's build/runtime logic.

FROM alpine:latest
CMD ["echo", "Hello from your vps-deploy-template container! Replace this Dockerfile with your app logic. Made by vijitdua.com :D"]

# --- Examples below ---

# Example 1: Node.js (Next.js/Express)
# FROM node:20-slim AS build
# WORKDIR /app
# COPY package*.json ./
# RUN npm ci
# COPY . .
# RUN npm run build
# FROM node:20-slim
# WORKDIR /app
# COPY --from=build /app/.next ./.next
# COPY --from=build /app/package*.json ./
# RUN npm ci --only=production
# EXPOSE 3000
# CMD ["npm", "start"]

# Example 2: Python (FastAPI/Flask)
# FROM python:3.11-slim
# WORKDIR /app
# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt
# COPY . .
# EXPOSE 8000
# CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# Example 3: Go
# FROM golang:1.21-alpine AS build
# WORKDIR /app
# COPY . .
# RUN go build -o main .
# FROM alpine:latest
# WORKDIR /app
# COPY --from=build /app/main .
# EXPOSE 8080
# CMD ["./main"]
