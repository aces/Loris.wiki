**[[HOME|Home]]** > **[[SETUP|Setup]]** > **[[SECURITY: ENABLING SSL|Security: Enabling SSL]]**

### Enable SSL module in apache

```bash
sudo a2enmod ssl
```
### Edit /etc/apache2/sites-available/$projectname

- VirtualHost port: change to *:443 (ssl) instead of *:80 (http)
- Verify: SSL Engine On 
- SSL certificate: ensure that you have an SSL certificate (contact us if you have questions)

### Restart Apache

```
sudo /etc/init.d/apache2 restart
```