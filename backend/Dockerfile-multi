# Stage 1: Install and prepare the backend application
FROM node:20-alpine AS build

# Set the working directory for the backend
WORKDIR /app

# Copy package manifests for dependency installation
COPY package.json package-lock.json ./

# Install dependencies using the lockfile
RUN npm ci

# Copy the backend source code
COPY . .

# Remove development dependencies
RUN npm prune --omit=dev

# Stage 2: Create the production runtime image
FROM node:20-alpine AS production

# Set the working directory in the final image
WORKDIR /app

# Configure the application for production
ENV NODE_ENV=production

# 1. Install curl using root privileges so the healthcheck can use it
RUN apk add --no-cache curl

# Copy the prepared application and dependencies
# Set ownership to the non-root Node.js user
COPY --from=build --chown=node:node /app /app
COPY --from=build /app/middleware ./

# Document the backend port
EXPOSE 5000

# 2. Add the HEALTHCHECK instruction (assumes your health route is /health or /)
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1

# Run the application as a non-root user
USER node

# Start the Express backend
CMD ["npm", "start"]
