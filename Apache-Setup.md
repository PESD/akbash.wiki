## vhost conf file

We use mod_wsgi to run Django over Apache. Here is a sample site conf file:

```
<VirtualHost *:80>

        ServerAdmin webmaster@localhost

        Alias /static /opt/akbash/prod/static
        <Directory /opt/akbash/prod/static>
                Require all granted
        </Directory>


        <Directory /opt/akbash/prod/akbash>
          <Files wsgi.py>
            Require all granted
          </Files>
        </Directory>

        # WSGI config. Note settings for Authentication pass-thru, virtualenv path and process-group. 
        WSGIPassAuthorization On
        WSGIScriptAlias / /opt/akbash/prod/akbash/wsgi.py process-group=akbash
        WSGIDaemonProcess akbash python-home=/opt/akbash/virtualenv/akbash-prod python-path=/opt/akbash/prod
        WSGIProcessGroup akbash 


        ErrorLog ${APACHE_LOG_DIR}/akbash-error.log
        CustomLog ${APACHE_LOG_DIR}/akbash-access.log combined

</VirtualHost>
```

