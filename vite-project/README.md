Now I can see the likely problem in your Dockerfile.

Your Dockerfile is generally good, and your Compose port mapping is correct. However, your Vite server is not explicitly configured to listen on 0.0.0.0.

Although your package.json currently has "dev": "vite --host", let's make the configuration explicit in the Dockerfile and Compose file.

1. Update your Dockerfile

Replace the last line:

dockerfile

CMD npm run dev

With:

dockerfile

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]

Your final Dockerfile should look like this:

dockerfile


FROM node:20-alpine

RUN addgroup app && adduser -S -G app app

WORKDIR /app

COPY package*.json ./

USER root
RUN chown -R app:app /app
USER app

RUN npm install

COPY --chown=app:app . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]


2. Update docker-compose.yml

Use:

yaml


services:
  web:
    build:
      context: .
    ports:
      - "5173:5173"
    volumes:
      - .:/app
      - /app/node_modules


3. Rebuild your Docker container

Run these commands in PowerShell:

powershell

docker compose down
docker compose build --no-cache
docker compose up

4. Verify the result

You should see something similar to:

text

VITE v8.4.3 ready

Local:   http://localhost:5173/
Network: http://172.x.x.x:5173/

Then visit:

http://localhost:5173/ (http://localhost:5173/?utm_source=chatgpt.com)

5. If it still doesn't work

Run:

powershell

docker compose exec web sh

Inside the container, run:

sh

wget -qO- http://localhost:5173/

If you receive HTML, Vite is responding inside the container.

One more thing: Your Dockerfile uses a non-root user (app), which is a good security practice. However, your bind mount (.:/app) can introduce Windows/Linux file-permission or dependency issues.

If the problem persists, share the output of:

powershell

docker compose ps
docker compose logs web

We can pinpoint the issue from those results.