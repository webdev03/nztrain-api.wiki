**Welcome to the nztrain-api wiki!**

On the side, you can see the different pages here. More pages will be added soon!

# Importing & logging in

This package is ESM-only, but it is easy to transition to ESM in a new project.

```ts
import { NZTrain } from "nztrain-api"; // Import the package

const client = await NZTrain.init({
  username: "Admin", // Change this to your real username!
  password: process.env.NZTRAIN_PASSWORD // Use an environment variable for better security!
});

// Do further operations here with the `client`
```