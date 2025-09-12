
## Get Demo Mode Running

You can follow the article for [Demo Mode](Download,-Install-and-Run-LiveReview) and make sure the software is running first in your target server.

When you run `lrops.sh status` you should something like as follows:

<img width="950" height="335" alt="image" src="https://github.com/user-attachments/assets/4383bf57-1324-4cfa-b5f7-dadb126b971d" />





## Update Configuration

The next task is to turn on the production mode. 

Run `lrops.sh set-mode prod` and enter "y" to continue:

<img width="900" height="650" alt="image" src="https://github.com/user-attachments/assets/44665ee3-2596-4e0a-b5a0-0b00aad8a8f9" />

You should see success message:

<img width="900" height="180" alt="image" src="https://github.com/user-attachments/assets/2bdfded6-09b1-40dc-9f23-776cc89f7d69" />


Run `lrops.sh show-mode` to confirm:

<img width="900" height="398" alt="image" src="https://github.com/user-attachments/assets/a89bf1cb-eadf-47e3-a5a4-c75cddcad280" />

## Setup Reverse Proxy

The goal now is to:

1. Point `yourdomain.com` or `livereview.yourdomain.com` to your production server
2. Get a reverse proxy to handle requests
3. Pass the requests correctly to our docker containers
4. Make sure SSL (https) works correctly

This can be achieved in many ways. For reverse proxy you can use nginx, caddy, apache or any other tool of your
choice.

The first task is to setup an `A` record in your DNS manager such as Namecheap, GoDaddy or AWS Route 53, etc 
so that `yourdomain.com` or `livereview.yourdomain.com` routes traffic to your server's public IP `A.B.C.D`.

For example, in `hexmos.com` case - you can see the namecheap configuration as follows:

<img width="900" height="460" alt="image" src="https://github.com/user-attachments/assets/75115252-2981-4b16-a42b-556e6bc582d8" />


You can use [DNS Propagation Checker](https://www.google.com/search?q=dns+propagation&prmoud=ivns&sxsrf=AE3TifN_MBHxhptw3SIfZL21ExkeZRECVw:1757671771249&dpr=1.5) or `dig` command to validate this.

It looks like this in our case - you can still a few locations still waiting to get propagated:

<img width="900" height="440" alt="image" src="https://github.com/user-attachments/assets/9ccac40b-2715-45dc-9f69-fa1223607d64" />


Run `lrops.sh help nginx` or `lrops.sh help caddy` or `lrops.sh help apache` to get reverse proxy-specific
instructions on how to route this traffic to the containers.

Finally - you will need SSL certificates to secure the configuration. You can do `lrops.sh help ssl` to get
some guidance. Usually you can use [let's encrypt](https://letsencrypt.org/) to get a certificate for free
using their `certbot` command. You can also probably get it via Cloudflare or your organization's administrators
can help you get a certificate.

This is a pretty standard thing to do for setting up any website or webapp. If you are facing any issues in
your particular circumstance in getting this to work - just [Create an Issue](https://github.com/HexmosTech/LiveReview/issues) and
our team will help you out.

The result of this step is that you can open `https://yourdomain.com` or `https://livereview.yourdomain.com` to
get the login screen for LiveReview. And when you look at the URL bar - you can see that there is a valid SSL
certificate protecting transactions with the service.

TODO: Insert Screenshot

## Set Production URL
## Update Webhooks
## Trigger Review via Reviewer Assignment