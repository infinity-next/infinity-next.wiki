```
<VirtualHost *:80>
	# Accepts http://infinity.next or any subdomain.
	ServerName	infinity.next
	ServerAlias	*.infinity.next
	
	# /var/www/next is where the composer.phar and all other directories are listed.
	# This will be different based on how your webserver is set up.
	# DocumentRoot must be the /public/ directory.
	DocumentRoot /var/www/next/public
	
	# index.php is our front-end controller.
	# All requests must go through it.
	DirectoryIndex	index.php
	
	# XSendFile is an OPTIONAL module, but I strongly suggest installing it.
	# Without XSendFile, PHP has to serve your files, which is slow and consumes
	# many more resources than XSendFile would.
	XSendFile	On
	# XSendFile utilizes contents in your /storage/ directory.
	XSendFilePath	/var/www/next/storage
</VirtualHost>
```