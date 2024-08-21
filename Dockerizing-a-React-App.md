Inside a `Dockerfile.dev` we had the following configuration as of 5 years ago:

```
FROM node:alpine
WORKDIR '/app'
COPY ./package.json ./
RUN npm install
COPY . .
CMD ["npm","run","start"]
```

However, to avoid bugs we now need a specific version of Node:

```
FROM node:16-alpine
WORKDIR '/app'
COPY ./package.json ./
RUN npm install
COPY . .
CMD ["npm","run","start"]
```
Then to ensure this works we run the `docker build` command inside of the client directory and specify the `Dockerfile.dev` file as the Docker file of choice like so:

```bash
cd client
docker build -f Dockerfile.dev .
```
The period means use the current directory and I have to be inside the `client` directory, this is where the concept of build context is important. Now before you run the above commands, ensure your Docker Desktop is up and running, otherwise you will get some Docker daemon error of some sort.

After the build is done we are going to run the command: `docker run 


