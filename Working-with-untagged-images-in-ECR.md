### What are untagged images

Untagged images are images that lost their tags after being uploaded to AWS ECR.

Suppose you have an image with specific tag, for example `myimage:1.0`. Then, if you build and upload new image with the same tag, the original image becomed untagged and is displayed as `<untagged>` in ECR console.

### Are untagged images supported by aws-ecr-cross-account-clone tool? ###

These images could not be supported as is, because docker is not able to pull untagged image from ECR.

### How to clone untagged image ###

There is a way to assign a new tag to untagged image, refering it by SHA checksum.

```
MANIFEST=$(aws ecr batch-get-image --repository-name myimage --image-ids imageDigest=sha256:........ --query 'images[].imageManifest' --output text)
aws ecr put-image --repository-name myimage --image-tag newtag --image-manifest "$MANIFEST"
```

After that, an image could be cloned by the aws-ecr-cross-account-clone tool.
