The purpose of this page is to document the installation process of RedCloud with the AWS EC2 environment.

### Step One Configuring You AWS EC2 environment
To begin, you will first need to create a free amazon AWS account [here](https://aws.amazon.com/).
Once you have signed in you will be greeted with a page that looks like this:
<img width="1680" alt="Screen Shot 2022-10-12 at 6 59 18 PM" src="https://user-images.githubusercontent.com/70776319/195463067-45f7bb8e-d3ab-4e13-a9fe-69a3d1a5df0b.png">
To begin, select the EC2 option found here:
<img width="929" alt="Screen Shot 2022-10-12 at 7 01 48 PM" src="https://user-images.githubusercontent.com/70776319/195463525-e98ec487-6aeb-4c06-ab65-ae8fb720e6b9.png">
This will bring you to your EC2 dash board. From here you want to select the orange "Launch instance" button found on your dash board. This will bring you to the following page:
<img width="1407" alt="Screen Shot 2022-10-12 at 7 04 58 PM" src="https://user-images.githubusercontent.com/70776319/195463756-b0b98335-aeea-4c16-b24d-2de1bba84ff0.png">
You can name you instance anything, for the sake of my example, I used redcloud. The most important things of not here are selecting the "ubuntu" option from the OS image selection. You are also going to need to generate a key pair under the "Key Pair" section. Make sure to download your keys, and that you have the proper keys selected.
The only other important thing of not here is that you set the storage size to 20 gigs.
Once everything has been configured this way, hit the orange "Launch Instance" button.

Once the instance has been launched, return to your EC2 dash board and click on the "instances (running)" option. Select the instance ID of your running instance and navigate to the security tab found here:
<img width="1680" alt="Screen Shot 2022-10-12 at 7 16 59 PM" src="https://user-images.githubusercontent.com/70776319/195465052-90b89a5e-d1eb-424f-bfbe-bfa366bfafb5.png">
Once in the security tab, select your only security group under the "security groups" section. Within the next page, select the "edit inbound rules" option found here:
<img width="1678" alt="Screen Shot 2022-10-12 at 7 19 26 PM" src="https://user-images.githubusercontent.com/70776319/195465255-8643a9cc-82ae-4710-b37f-580875b84c3b.png">
It is important that we do this step because by default the AWS server only allows TCP traffic over port 22 in, and will not allow any other kind of connection in. This is what will allow us to access the web-hosted Portainer UI within out RedCloud Environment.

After the rules have been set you can go back to your EC2 dashboard and instances page. Up at the top there is a "connect" option that will give you the correct ssh command to connect to your instance. Copy this command and open up your terminal.

