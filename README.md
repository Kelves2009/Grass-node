# Grass-node
# Use official Node.js base image
FROM node:18

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm install

COPY . .

CMD ["npm", "start"]
{
  "name": "grass-node",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "grass-client": "latest"
  }
}
const grass = require("grass-client");

const apiKey = process.env.GRASS_API_KEY;
if (!apiKey) {
  console.error("❌ Missing GRASS_API_KEY environment variable");
  process.exit(1);
}

console.log("🚀 Starting Grass node...");
grass.start({ apiKey });
GRASS_API_KEY=your_key_here
