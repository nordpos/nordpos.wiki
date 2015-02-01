## Install servlet container
### Install Tomcat 7 for Ubuntu 14.04
Run the following command to start the installation Tomcat 7:
```bash
$ sudo apt-get install tomcat7
```
With the following command, you will be install the Tomcat web interface (manager webapp):
```bash
$ sudo apt-get install tomcat7-admin
```
After installation, you must add a login to our Tomcat server. You will do this by editing the `tomcat-users.xml` file:
```bash
$ sudo nano /etc/tomcat7/tomcat-users.xml
```
You need to implement this section:
```xml
<tomcat-users>
    <user username="admin" password="password" roles="manager-gui,admin-gui"/>
</tomcat-users>
```
Save and quit the `tomcat-users.xml` file. To put you changes into effect, restart the Tomcat service:
```bash
$ sudo service tomcat7 restart
```
### Deploy Java servlet
Download a last release of the web-application servlet. Now available three type of packages:
* [online-retail](https://sourceforge.net/projects/nordpos/files/online-retail/);
* [product-catalog](https://sourceforge.net/projects/nordpos/files/product-catalog/); 
* [restaurant-service](https://sourceforge.net/projects/nordpos/files/restaurant-service/).

Before continue, you can unzip `web-application.war` and change context parameters of your servlet. After you need open the Tomcat web management interface in a web browser: 
```bash
http://your_ip_address:8080/manager
```
You will by select Java servlet package in **WAR file to deploy** section of the web management interface: 

![Tomcat servlet deploy](https://cloud.githubusercontent.com/assets/1005780/4734142/5b1421b4-59d0-11e4-8b20-876e935309f6.png)

After deployed you can management a product catalog servlet in the **Applications** section:

![Product catalog deployed](https://cloud.githubusercontent.com/assets/1005780/4734194/f9890e36-59d0-11e4-83ec-ecb2fa8cc8f2.png)

## Set context parameters
### Database parameters
The ORMLite library of the servlet uses the settings for JDBC connection to the database of your application. You need change the values of the servlet context parameters in `/WEB-INF/web.xml`.

```xml
    <context-param>
        <param-name>db.URL</param-name>
        <param-value>jdbc:mysql://localhost:3306/demo-database?useUnicode=yes&amp;characterEncoding=UTF-8</param-value>
    </context-param>

    <context-param>
        <param-name>db.user</param-name>
        <param-value>dbuser</param-value>
    </context-param>
    
    <context-param>
        <param-name>db.password</param-name>
        <param-value>dbpassword</param-value>
    </context-param>
```
### Application parameters
Also you need set application `ID` in the `/WEB-INF/web.xml`. Example, the `ID` parameter of Openbravo POS is an `openbravopos`.

```xml
    <context-param>
        <param-name>db.application.id</param-name>
        <param-value>openbravopos</param-value>
    </context-param>
```
## Upgrade application database
Before start servlet you need upgrade [Openbravo POS](http://sourceforge.net/projects/openbravopos/), [uniCenta oPOS](http://sourceforge.net/projects/unicentaopos/) and [Wanda POS](http://sourceforge.net/projects/wandaposdapos/) database.
### Create CODE field
You need insert new field to `CATEGORIES` of [Openbravo POS](http://sourceforge.net/projects/openbravopos/), [uniCenta oPOS](http://sourceforge.net/projects/unicentaopos/) and [Wanda POS](http://sourceforge.net/projects/wandaposdapos/) applications. Add `CODE` column to `CATEGORIES` table for generate barcode of the product.
```sql
   ALTER TABLE CATEGORIES ADD COLUMN CODE VARCHAR(255);
```
### Create VALIDFROM field
Upgrade TAXES table for supported a new tax logic algorithm for [uniCenta oPOS](http://sourceforge.net/projects/unicentaopos/) and [Wanda POS](http://sourceforge.net/projects/wandaposdapos/) applications. Add `VALIDFROM` column to `TAXES` table.
```sql
ALTER TABLE TAXES ADD COLUMN VALIDFROM DATETIME DEFAULT '2001-01-01 00:00:00' NOT NULL;
```
***
**These changes do not affect to the compatibility the desktop POS and web-servlet, after upgrade you can use both the Openbravo POS and mobile POS back-end.**