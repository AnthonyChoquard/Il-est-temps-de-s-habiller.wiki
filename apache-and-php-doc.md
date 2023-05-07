## Installer Apache 2.4 avec PHP-FPM sur Debian 11

1. Ouvrez une session ssh en tant qu'utilisateur root sur votre serveur Debian 11.
2. Mettez à jour votre liste de paquets en exécutant la commande suivante :

  ```
   apt update
   ```

3. Installez Apache 2.4 en exécutant la commande suivante :

  ```
   apt install apache2
   ```

4. Installez PHP-FPM en exécutant la commande suivante :

  ```
   apt install php-fpm
   ```

5. Activez le module proxy_fcgi en exécutant la commande suivante :

  ```
   a2enmod proxy_fcgi
   ```

6. Créez un fichier de configuration pour votre site Web en exécutant la commande suivante :

  ```
   nano /etc/apache2/sites-available/pretashabiller.conf
   ```

  Remplacez "monsite" par le nom de votre site Web.

7. Ajoutez les lignes de configuration suivantes dans votre fichier de configuration de site Web :

  ```apache
   <VirtualHost *:80>
       ServerName pretashabiller.fr
       DocumentRoot /var/www/pretashabiller.fr/public_html

      <FilesMatch \.php$>
           SetHandler "proxy:unix:/run/php/php-fpm.sock|fcgi://localhost/"
       </FilesMatch>

      ErrorLog ${APACHE_LOG_DIR}/pretashabiller.fr_error.log
       CustomLog ${APACHE_LOG_DIR}/pretashabiller.fr_access.log combined
   </VirtualHost>
   ```

8. Enregistrez et fermez le fichier de configuration en appuyant sur "CTRL + X", puis "Y", puis "ENTRÉE".

9. Activez votre fichier de configuration de site Web en exécutant la commande suivante :

  ```
   a2ensite pretashabiller.fr
   ```

  Remplacez "monsite" par le nom de votre site Web.

10. Redémarrez Apache pour appliquer les modifications en exécutant la commande suivante :

  ```
   systemctl restart apache2
   ```

## Ajouter une sécurité de type SSL à votre site Web avec Certbot

1. Installez le client Certbot en exécutant les commandes suivantes :

  ```
   apt install certbot python3-certbot-apache
   ```

2. Demandez un certificat SSL Let's Encrypt pour votre domaine en exécutant la commande suivante :

  ```
   certbot --apache -d pretashabiller.fr
   ```

  Suivez les instructions à l'écran pour fournir des informations sur votre site Web et votre adresse e-mail. Lorsqu'on vous demande si vous souhaitez rediriger le trafic HTTP vers HTTPS, choisissez "Oui".