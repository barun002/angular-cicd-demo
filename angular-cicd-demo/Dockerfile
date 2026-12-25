# Stage 1 - Angular Build
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build -- --configuration production

# Stage 2 - Nginx Server
FROM nginx:alpine

COPY --from=build /app/dist/angular-cicd-demo/browser/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]