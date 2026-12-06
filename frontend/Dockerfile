FROM node:24 AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:24-alpine AS serve

RUN npm install -g serve@14

COPY --from=build /app/dist /app/dist

WORKDIR /app

ENTRYPOINT ["serve", "-s", "dist"]
