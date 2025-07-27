# k8s-conf

This is my current K8s config for my local, single-node cluster. This is mostly focused on serving
various media content for the time being but will expand to other things like home assistant when i
find the time.

## structure

for whatever reason i've settled on `manifests/{NAME_SPACE}/app.yaml`, where `app.yaml` contains the
all the necessary kubernetes objects in order to standup the application.
