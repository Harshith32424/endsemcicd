# Step 1: Build stage
FROM node:18 AS build-stage
WORKDIR /app

# Copy local frontend code
COPY . .

# Install dependencies and build
RUN npm install
RUN npm run build

# Step 2: Serve with Tomcat
FROM tomcat:9-jdk17
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy the built React app
COPY --from=build-stage /app/dist /usr/local/tomcat/webapps/frontend/

EXPOSE 8080
CMD ["catalina.sh", "run"]
