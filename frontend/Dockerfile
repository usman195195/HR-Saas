# syntax=docker/dockerfile:1

# -- BUILD STAGE --
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# -- PRODUCTION STAGE --
FROM nginx:stable-alpine

# Copy the built static files from the build stage to the nginx html directory
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80 for nginx
EXPOSE 80

# The default nginx command will start the server
CMD ["nginx", "-g", "daemon off;"]
