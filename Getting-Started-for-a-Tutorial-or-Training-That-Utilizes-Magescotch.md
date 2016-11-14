Ensure you have the latest version of VirtualBox installed - https://www.virtualbox.org/wiki/Downloads

Ensure you have the latest version of Vagrant installed - https://www.vagrantup.com/downloads.html

From a terminal, run: 

git@github.com:joshuaswarren/magescotch.git

cd magescotch

vagrant box update

vagrant up

When you're done for the day, run 'vagrant halt' from the terminal to halt the virtual machine so that it's no longer running and using system resources/battery life/etc.

The 'vagrant box update' command, above, ensures you have the latest version of Magescotch's virtual machine image. This command can take a long time to complete (it's approximately a 3GB download) on conference wifi, so be prepared for that. 

You will now have a Magento 2 installation at magescotch/public/magento2/ - any edits you make there will be reflected at http://192.168.33.10/magento2/

You can add new projects to magescotch/public/ and they will appear at http://192.168.33.10/

You can connect to the virtual machine using the command 'vagrant ssh' and then operate like you normally would on any Linux server. The MySQL username is dev and the MySQL password is dev. 