# ---- Build Stage ----
FROM node:16-alpine AS builder
WORKDIR /app
COPY . .

RUN npm install
RUN npm run build

# ---- Nginx Serve Stage ----
FROM nginx:alpine

# ✅ FIXED: Correct folder name from Angular build output
COPY --from=builder /app/dist/frontend_ /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
