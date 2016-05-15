# Preparation
After installing all prerequisite software, create the database and database service account.
```bash
# create database
mysql -e "CREATE DATABASE privypaste;"

# best practice is to set the host field to the narrowest subset possible
mysql -e "CREATE USER 'privypaste'@'%' IDENTIFIED BY '<password>';"

# set permissions for database service account
mysql -e "GRANT SELECT, INSERT, UPDATE, DELETE ON privypaste.* TO 'privypaste'@'%'; FLUSH PRIVILEGES;"

# if you plan on running MySQL and your HTTP server on the same device, you can limit the connectivity scope to just the localhost for added security
mysql -e "GRANT SELECT, INSERT, UPDATE, DELETE ON privypaste.* TO 'privypaste'@'127.0.0.1'; FLUSH PRIVILEGES;"
```

Configure Apache how you would like. You can set it up as virtual hosts, SSL or non-SSL (we recommend SSL), etc.
  * The only requirements are that
    * the DocumentRoot directive must be set to the application file directory (/opt/privypaste/web by default)
    * the directory section for the application files has the `AllowOverride All` directive. [More info on that directive can be found here.](https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride)
    * mod_rewrite is turned on
  * Example Apache configs are show below, and should work with most installations.
  
## Ubuntu-based OS
```
<IfModule mod_ssl.c>
	<VirtualHost _default_:443>
        # this is important, and must point towards this directory
		DocumentRoot /opt/privypaste/web

        <Directory /opt/privypaste/web/>
			Options Indexes FollowSymLinks
			AllowOverride All
			Order allow,deny
            Allow from all
            Require all granted
		</Directory>

		LogLevel warn

		ErrorLog /opt/privypaste/logs/web-errors.log
		CustomLog /opt/privypaste/logs/web-access_log combined

		SSLEngine on

        # Replace these with your own TLS certificates
		SSLCertificateFile	/etc/ssl/certs/ssl-cert-snakeoil.pem
		SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key

		<FilesMatch "\.(cgi|shtml|phtml|php)$">
            SSLOptions +StdEnvVars
		</FilesMatch>

		BrowserMatch "MSIE [2-6]" \
            nokeepalive ssl-unclean-shutdown \
            downgrade-1.0 force-response-1.0
		# MSIE 7 and newer should be able to use keepalive
		BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

		# Cipherlist [ via cipherli.st ]
		SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
		SSLProtocol All -SSLv2 -SSLv3
		SSLHonorCipherOrder On
		# Requires Apache >= 2.4
		SSLCompression off 
	</VirtualHost>
</IfModule>
```

## Debian-based OS
```
<IfModule mod_ssl.c>
	<VirtualHost _default_:443>
        # this is important, and must point towards this directory
		DocumentRoot /opt/privypaste/web

        <Directory /opt/privypaste/web/>
			Options Indexes FollowSymLinks
			AllowOverride All
			Order allow,deny
            Allow from all
            Require all granted
		</Directory>

		LogLevel warn

		ErrorLog /opt/privypaste/logs/web-errors.log
		CustomLog /opt/privypaste/logs/web-access_log combined

		SSLEngine on

        # Replace these with your own TLS certificates
		SSLCertificateFile	/etc/ssl/certs/ssl-cert-snakeoil.pem
		SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key

		<FilesMatch "\.(cgi|shtml|phtml|php)$">
            SSLOptions +StdEnvVars
		</FilesMatch>

		BrowserMatch "MSIE [2-6]" \
            nokeepalive ssl-unclean-shutdown \
            downgrade-1.0 force-response-1.0
		# MSIE 7 and newer should be able to use keepalive
		BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

		# Cipherlist [ via cipherli.st ]
		SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
		SSLProtocol All -SSLv2 -SSLv3
		SSLHonorCipherOrder On
		# Requires Apache >= 2.4
		SSLCompression off 
	</VirtualHost>
</IfModule>
```

## CentOS-based OS
```
Listen 443 https

SSLSessionCache         shmcb:/run/httpd/sslcache(512000)
SSLSessionCacheTimeout  300

SSLRandomSeed startup file:/dev/urandom  256
SSLRandomSeed connect builtin
#SSLRandomSeed startup file:/dev/random  512
#SSLRandomSeed connect file:/dev/random  512
#SSLRandomSeed connect file:/dev/urandom 512

SSLCryptoDevice builtin

##
## SSL Virtual Host Context
##

<VirtualHost _default_:443>
	# this is important, and must point towards this directory
        DocumentRoot /opt/privypaste/web

        <Directory /opt/privypaste/web/>
            Options Indexes FollowSymLinks
            AllowOverride All
            Order allow,deny
            <IfVersion < 2.4>
                Allow from all
            </IfVersion>
            <IfVersion >= 2.4>
                Require all granted
            </IfVersion>
        </Directory>

	ErrorLog /opt/privypaste/logs/web-errors.log
	TransferLog /opt/privypaste/logs/web-access_log
	LogLevel warn

        SSLEngine on

        # Replace these with your own TLS certificates
        SSLCertificateFile  /etc/pki/tls/certs/ca.crt
        SSLCertificateKeyFile /etc/pki/tls/private/ca.key

        <FilesMatch "\.(cgi|shtml|phtml|php)$">
            SSLOptions +StdEnvVars
        </FilesMatch>

        BrowserMatch "MSIE [2-6]" \
            nokeepalive ssl-unclean-shutdown \
            downgrade-1.0 force-response-1.0
        # MSIE 7 and newer should be able to use keepalive
        BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

        # Cipherlist [ via cipherli.st ]
        SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
        SSLProtocol All -SSLv2 -SSLv3
        SSLHonorCipherOrder On
        # Requires Apache >= 2.4
        SSLCompression off 
</VirtualHost>
```

Verify that PHP is installed along with the proper packages for it to work with Apache, and we should be set to install the application files.
  
# Installation
Once the prereq software is installed, configured, and running, run the installation script which will guide you through the rest of the process of setting up PrivyPaste. The installation script can be found in `$APP_FILES/install/` and is called `install.sh`.

# Configuration
After the application has been installed, we can configure it.

## Database Configs
One thing that needs configuration by the user with this application are the database settings. The file for this is located at `/opt/privypaste/web/PrivyPaste/conf/db.php`.
Open up this file for editing and add in each field with the values for your installation. An example is included below:
```
        // DB SETTINGS
        define('DB_HOST', 'localhost');
        define('DB_NAME', 'privypaste');
        define('DB_USER', 'privypaste');
        define('DB_PASS', 'testpassword1');
```

## PKI Settings
*NOTE: this step is only needed if you are using your own or previously-generated keys. If you generated them via the installer, everything is already setup.*

If you generated the keys on your own or are using otherwise specific certs, move them to the PKI folder for PrivyPaste (`/opt/privypaste/pki/`) and set the correct permissions. After that, you can either rename them
to `encryption_key.bin` and `hmac_key.bin` and no additional configuration is needed or you can update the PKI configuration file with the filenames.

The PKI config file is located at `/opt/privypaste/web/PrivyPaste/conf/pki.php`. Update each filename string to reflect your keys and PKI configuration should be complete.

At this point, you should be able to point your browser at this server and access the application. The URL will be in the format `http(s)://pp.example.com/PrivyPaste/`.