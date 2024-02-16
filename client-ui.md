# The Client UI

## My Models

<img width="1096" alt="Screenshot 2024-01-12 at 14 47 01" src="https://github.com/art-e-fact/RoboProp/assets/68368403/fb2de58e-94f8-4153-94d6-6aae93949ee1">

Has a paginated view of all currently available models your instance of RoboProp. Clicking on a model will show more details (if available)

### Upload

Allows you to upload your own model (as a zip) to the RoboProp Fileserver. This will be automatically unzipped when placing onto the server, so (if using RoboProp together with Robostage) the model should have the following structure:

```
|- **.sdf
|- **.config
|- assets
||- **.obj
||- **.mtl
||- **.glb
||- ...
|- thumbnails
|| - **.jpg / png
```

### Update Blenderkit Models

* This will rerun all existing models (That were originally taken from blenderkit) back through the conversion process. Useful when Upgrading versions of Roboprop

### Categories -> TODO

## Find Models

* This page allows you to search on both Fuel and Blenderkit (Free or Pro if you have a Pro account) for models, and then upload them directly to your RoboProp Server. Blenderkit models will be converted by RoboProp to both object and gltf formats, and an sdf file will also be created ready to be used by Gazebo, and will be available for RoboStage (if using), to see and utilise. Click the `+` icon from a search result to add it to RoboProp.
* You can also directly search for a Blenderkit model using its Asset Base ID.

## My Worlds: TODO

## RoboStage: TODO