Welcome to the Security-Camera wiki!
After an odd incident at the house I decided on the need for a securitty camera.  But do not trust these companies not to leak passwords or have the photos leak. I don't walk around naked, not that ANYONE wants to see that, but I'm not 100% covered either.


I figure with a PIR sensor, a Raspbery Pi camera and using a private AWs S3 bucket, I capture the images.


The basic coding of sensing motion with a PIR motion sensor that triggers capturing images or videos with the camera is easy.  Pushing the images to S3 is a nice add.


Since this is a Pi, so not need to use a simple single process.  One process to capture, one to kick off max N push processes.  S3 upload speeds do not saturate most home internet connections.  So push thart data as fast as you can.  Most;y because if someone really does break in, get at leasat. One image uploaded before the person sees and destroys the Pi could make all the difference in the world.  Paranoid much :-D.


I will be testing both the basic and IR camera. Will test PIR as well as ultrasonic.  Lidar would be fun, but those are a bit costly.

The basics for getting this going is simple.
* Prototyping setup
* AWS setup
  * There are plenty of resources on how to this.
  * Create your AWS root account. I would recommend if possible, an email different from the email used for shopping.
  * Create an admin user.  This is your primary user.  You never use the root account.
  * Create a user that only has S3 full access. For better security learn how to create a custom policy that allows write only access to an existing bucket.  No console access required for this user.
  * Create the PRIVATE bucket. Make sure you have at least AWS-256 at rest security.  Add cloudtrail, object level monitoring.  Use Cloudwatch if you want.
  * For the console access accounts, load Authy and turn on 2FA.
* pir sensor setup 
  * [https://maker.pro/raspberry-pi/tutorial/how-to-interface-a-pir-motion-sensor-with-raspberry-pi-gpio](https://maker.pro/raspberry-pi/tutorial/how-to-interface-a-pir-motion-sensor-with-raspberry-pi-gpio)
* Pi Camera - not the IR
  * if you connect the IR camera module you will get errors. Will add instructions for the IR camera later
  * https://projects.raspberrypi.org/en/projects/getting-started-with-picamera/4
  