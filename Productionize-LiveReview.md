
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
## Set Production URL
## Update Webhooks
## Trigger Review via Reviewer Assignment