FROM node:26.14.0-alpine

WORKDIR /app

COPY --chown=node:node package*.json ./
RUN npm install && chown -R node:node /app/node_modules

COPY --chown=node:node . .

EXPOSE 3000

USER node

CMD ["npm", "start"]