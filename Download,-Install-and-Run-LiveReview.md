LiveReview is built to run in a Linux operating system or environment.

It assumes Docker (with `docker-compose` support) is available in the system. I recommend installing Docker first from [official site](https://docs.docker.com/engine/install/ubuntu/). If you're on Ubuntu - we recommend using `apt` based installed rather than `snap` based ones. Although - we do have made it work on `snap` based ones - they're not ideal due to the various limitations they pose.

If you're ready with docker, start the app like this:

```
# Quick demo setup (localhost only, no webhooks)
curl -fsSL https://raw.githubusercontent.com/HexmosTech/LiveReview/main/lrops.sh | sudo bash -s -- setup-demo

# Or use the express flag (same as demo mode)
curl -fsSL https://raw.githubusercontent.com/HexmosTech/LiveReview/main/lrops.sh | sudo bash -s -- --express
```

It'll ask for your `sudo` password and will download all the necessary containers, configuration and so on for you to get basic access. Here I am adding `--force` to the end of command because I want to replace an existing installation:

<img width="900" height="430" alt="image" src="https://github.com/user-attachments/assets/16c47eaf-b181-41c0-8292-d1f0dc32c9c1" />

Once installation is complete - you'll get details on where you can access the app:

<img width="650" height="475" alt="image" src="https://github.com/user-attachments/assets/3c8c5d68-1e28-438f-b0bd-81630d2adec0" />


