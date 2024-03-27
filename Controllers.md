# Overview

Every controllers is its own route, and consists of the necessary CRUD operations needed. It also has its own service (put link to service page).

# Create a new controller

To create a new controller, run the following command:

```bash
nest g controller [controllerName]
```

# Naming

`nest g controller` will automatically create a new folder in `src` with `[name].controller.ts` and `[name].controller.spec.ts` (used for testing).

Nest will automatically add Controller to the end of the class name, so do not write `[name]Controller` when creating a new controller.

# Using the controller

