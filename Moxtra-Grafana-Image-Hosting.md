If you are using the [Moxtra.Chat Adapter](https://github.com/RocketChat/hubot-rocketchat), you do not need to take any additional steps for uploading images to a third party service.

Note that if you have configured [[Amazon S3 Image Hosting]], that service will be used instead.

| Configuration Variable | Required | Description                |
| ---------------------- | -------- | -------------------------- |
| `MOXTRA_CLIENTID`      | **Yes**  | URL to your Moxtra.Chat instance (already configured with the adapter) |
| `MOXTRA_CLIENT_SECRET` | **Yes**  | Bot secret (already configured with the adapter) |
| `MOXTRA_API_ENDPOINT`  | **Yes**  | Moxtra endpoint (already configured with the adapter) |