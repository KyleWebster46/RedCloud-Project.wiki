### Missing Image
One of the known issues with RedCloud is the "missing image" error. When one of the templates are selected from the list, sometimes an error will occur that says "missing image", and the container will refuse to launch. This is caused by the templates.yml file that runs in the background of RedCloud.

The way RedCloud works is, when you select a template from the Portainer UI, RedCloud looks through it's templates.yml file for a certain image linked with that template. It then looks on docker hub for the image name it finds within the yml file. The issue is, that over time the name of these images and containers have changed on docker hub, so the image names that are saved within the .yml file are no longer valid.

The fix for this is to head to the "redcloud" directory and find the "templates" directory.
<img width="575" alt="Screen Shot 2022-10-13 at 10 15 25 AM" src="https://user-images.githubusercontent.com/70776319/195621511-54535415-bbf4-4c96-a2f8-001e9d53a00f.png">

Enter the directory and look for the templates.yml file. Use your text editor of choice to open the file (Make sure to use sudo!). Each template is labeled within the file. Look through all of the images and cross check them with docker hub to insure that they are still relevant. For this example, I will be fixing the kali linux base template.

<img width="766" alt="Screen Shot 2022-10-13 at 10 21 39 AM" src="https://user-images.githubusercontent.com/70776319/195623208-ae294060-032e-47c1-b42a-b6771a9bc3b1.png">

The highlighted is the image RedCloud is searching for. By changing this, you change what RedCloud searches for on docker hub. In this example, I changed the image for Kali linux.
<img width="766" alt="Screen Shot 2022-10-13 at 10 57 24 AM" src="https://user-images.githubusercontent.com/70776319/195633236-e75672b1-54f2-4d96-813d-3ad92cf89099.png">

Save the changes to the file, and relaunch redcloud!