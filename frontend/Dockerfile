FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund

ARG REACT_APP_USER_SERVICE_URL=http://localhost:3001
ARG REACT_APP_PRODUCT_SERVICE_URL=http://localhost:3002
ARG REACT_APP_CART_SERVICE_URL=http://localhost:3003
ARG REACT_APP_ORDER_SERVICE_URL=http://localhost:3004

ENV REACT_APP_USER_SERVICE_URL=$REACT_APP_USER_SERVICE_URL \
    REACT_APP_PRODUCT_SERVICE_URL=$REACT_APP_PRODUCT_SERVICE_URL \
    REACT_APP_CART_SERVICE_URL=$REACT_APP_CART_SERVICE_URL \
    REACT_APP_ORDER_SERVICE_URL=$REACT_APP_ORDER_SERVICE_URL

COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
CMD ["nginx", "-g", "daemon off;"]
