FROM node:22.23.5-alpine as build
WORKDIR /app/frontend
COPY package*.json ./
RUN npm ci
COPY . .
ENV VITE_API_ORIGIN=/api
RUN npm run build
