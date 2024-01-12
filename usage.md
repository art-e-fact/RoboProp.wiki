# The Client UI

* [Client UI](./client-ui)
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

* This page allows you to search on both Fuel and Blenderkit (Free or Pro if you have a Pro account) for models, and then upload them directly to your RoboProp Server. Blenderkit models will be converted by RoboProp to both object and gltf formats, and will be available for RoboStage (if using), to see and utilise. Click the `+` icon from a search result to add it to RoboProp.
* You can also directly search for a Blenderkit model using its Asset Base ID.

## My Worlds: TODO

## RoboStage: TODO


# Calling and Using Models

Models can be called directly from the fileserver with the following url:

```
Headers: X-DreamFactory-Api-Key: {YOUR_FILESERVER_APP_API_KEY}
GET: {FILESERVER_URL}/files/models/{MODEL_NAME}/?zip=true
```
An example curl request:

```
curl -X GET "http://18.183.51.71/api/v2/files/models/TintinRocket/?zip=true"  -H "X-DreamFactory-API-Key: {API_KEY_HERE}" -o myfilename.zip
```

Note that the downloaded zip will include the parent folder "models" so you will need to move over the model_name directory to your simulator assets path.

## Fuel Models

Models added from Fuel will extract in the regular "fuel" manner and so can be called with `model.sdf` e.g in the case of Gazebo
```
<model name="my_model">
    <include>
        <uri>model_folder</uri>
    </include>
    <pose>0 0 0 0 0 0</pose>
</model>
```

## Blendkit Models

Blendkit models upon selection are converted to sdf format before being uploaded to the fileserver, and (at present) two mesh objects are provided, `.obj` (the default) and `.glb` (which stores more information about model shaders, but is incompatible with gazebo). As a result, there will be two `sdf` files (and two `config` files) created. Make sure to call the correct one based on your simulator:

* `model.sdf` (which will reference the .obj mesh)
* `gltf-model.sdf` (which will reference the .glb mesh)