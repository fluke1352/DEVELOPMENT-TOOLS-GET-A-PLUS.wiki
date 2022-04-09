## Docker Hub
Frontend : https://hub.docker.com/r/devtool09/team-9-frontend  
Backend : https://hub.docker.com/r/devtool09/team-9-backend

## สรุปการสร้าง Dockerfile

### Frontend Dockerfile

```dockerfile
FROM node:16-alpine

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app
COPY package.json .
COPY package-lock.json .
RUN npm install

COPY . .

RUN npm run build
EXPOSE 3000
CMD npm run start
```

`FROM node:16-alpine` : พวกเราเลือกใช้งาน node version 16 ในการพัฒนาโปรเจค  
`Run mkdir -p /usr/src/app` :  คำสั่งไว้สำหรับสร้าง Directory  
`WORKDIR /usr/src/app` : เราต้องการให้โปรเจคไปอยู่ใน Directory `/usr/src/app`  
`COPY package.json . && COPY package-lock.json .` ทำการ Copy File ที่ไว้สำหรับติดตั้ง Dependency ที่เราต้องการ  
`RUN npm install` : Run คำสั่งที่ไว้ติดตั้ง Dependency  
`COPY . .` : ทำการ Copy Project เราทั้งหมดไปลงใน Docker  
`RUN npm run build` : ใช้คำสั่ง Build Project  
`EXPOSE 3000` : ทำการ Expose Port 3000  
`CMD npm run start` : เมื่อทำการสร้าง Container ให้ใช้คำสั่งนี้  

<hr>

### Backend Dockerfile

```dockerfile
FROM node:16-alpine
WORKDIR /app

COPY package.json ./

RUN npm install --production

COPY . .

EXPOSE 8080
CMD [ "node", "server.js" ]
```


`FROM node:16-alpine` : ใช้ image node version 16  
`WORKDIR /app` : ทำงานใน Dependency `/app`  
`COPY package.json ./` : ทำการ Copy File ที่ไว้สำหรับติดตั้ง Dependency ที่เราต้องการ  
`RUN npm install --production` : Run คำสั่งที่ไว้ติดตั้ง Dependency  
`COPY . .` : ทำการ Copy Project เราทั้งหมดไปลงใน Docker  
`EXPOSE 8080` : ทำการ Expose Port 3000  
`CMD [ "node", "server.js" ]` : เมื่อทำการสร้าง Container ให้ใช้คำสั่งนี้  

<hr>

### Dockerignore
```docker
node_modules
```
เราไม่ต้องการให้ node_modules เข้าไปใน Docker