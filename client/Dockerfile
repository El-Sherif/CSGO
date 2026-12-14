FROM node:24

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm ci

COPY . .
# RUN cd client/ && npm install


# EXPOSE 5000
# EXPOSE 3000

# CMD [ "npm", "start" ]
