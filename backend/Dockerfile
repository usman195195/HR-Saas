# syntax=docker/dockerfile:1

# -- BUILD STAGE --
FROM node:20-alpine AS build

WORKDIR /usr/src/app

COPY package*.json ./

# In the build stage, we install all dependencies, including devDependencies
RUN npm install

COPY . .

# The build script will use the locally installed typescript compiler
RUN npm run build

# -- PRODUCTION STAGE --
FROM node:20-alpine AS production

WORKDIR /usr/src/app

# Copy only the package.json and package-lock.json
COPY package*.json ./

# Install only production dependencies
RUN npm install --omit=dev

# Copy the built artifacts from the build stage
COPY --from=build /usr/src/app/dist ./dist

EXPOSE 3001

# Use the start script defined in package.json
CMD [ "npm", "start" ]
