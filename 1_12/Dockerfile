FROM ubuntu:latest

RUN apt update

RUN apt install curl -y

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt install -y nodejs

WORKDIR /usr/src/app

COPY package* .

RUN npm install

COPY . .

RUN npm run build

RUN npm install -g serve

EXPOSE 5001


CMD ["serve", "-s", "-l", "5001", "build"]
