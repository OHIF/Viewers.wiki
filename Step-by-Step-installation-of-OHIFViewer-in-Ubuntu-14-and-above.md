Hi there,

It's a step-by-step guide to install the Ohif viewer

# Install requirements
* apt-get install nodejs-legacy
* apt-get install nodejs
* apt-get install mongodb
* apt-get install npm
* curl https://install.meteor.com/ | sh

# Create an external share to persist the exams
* cd /mnt/
* mkdir images
* mount -t cifs //IPAddres/Path images/ -o username=X,password=X

# Download/Clone the OHIFViewer repo
* cd /opt
* mkdir Viewers
* cd Viewers
* git clone https://github.com/OHIF/Viewers

# Run the Orthanc container as webdicom with permanent storage
* mount -t cifs //${IP_address}/${folder} /images -o username=${username},password=${password}
* docker run -d -P --name ohif -p 4242:4242 -p 8042:8042 -v /images:/var/lib/orthanc/db jodogne/orthanc-plugins 

NOTE: /images is the folder of the HOST machine where we want to store the images and it has been mounted with a shared folder in an external storage

# Prepare the MongoDB
* cd /
* mkdir /data
* cd data/
* mkdir db
* mongod &

# Install the OHIFViewer application
* cd /opt/Viewers/OHIFViewer/
* npm install --production
* export METEOR_PACKAGE_DIRS="/opt/Viewers/Packages/"
* export METEOR_SETTINGS=$(cat /opt/Viewers/config/orthancDICOMWeb.json)
* cd /opt
* mkdir ohif
* meteor build --directory /opt/ohif/  --allow-superuser (!NOTE: mandatory if ran as root)
* cd ohif/bundle/
* cd programs/server/
* npm install
* cd ../..
* export MONGO_URL=mongodb://localhost:27017/myapp
* export ROOT_URL=http://10.130.0.90:3000 (!NOTE: in case that you use FQDN you should replace the url to: http://FQDN:3000)
* export PORT=3000

# Run OHIFViewer
* cd opt/ohif/bundle/
* node main.js &

# Run OHIFViewer as a service
* npm install -g pm2
* pm2 start /opt/ohif/bundle/main.js

# Run after boot
* pm2 startup systemd
* sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u $user--hp /home/$user
(NOTE: $user is the user who ran pm2 startup)