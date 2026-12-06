FROM node:26.14.0-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npx prisma generate

EXPOSE 3000

USER node

CMD ["sh", "-c", "npx prisma migrate deploy && node server.js"]