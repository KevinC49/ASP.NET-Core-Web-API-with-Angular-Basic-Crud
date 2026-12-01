FROM node:12.22.12-buster AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --no-audit

COPY . .

RUN npm run build -- --output-path=dist/docker

FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist/docker/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
