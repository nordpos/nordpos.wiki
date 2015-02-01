# For Linux
## Setup Jetty 9 Web server
1) Run NORD POS configuration and enable stat-up web application server.
```
$ ./configure.sh
```

![Start-up Web Applications Server](https://cloud.githubusercontent.com/assets/1005780/5626492/8313c2b0-95b6-11e4-8d75-51ed1b0a543a.png)

2) After restart NORD POS you can open ROOT Java servlet in web browser by URL `http://localhost:8135/`.

![Web applications Welcome](https://cloud.githubusercontent.com/assets/1005780/5626657/792c9cc0-95b8-11e4-85e0-3b0585735cb6.png)

3) Also, if you need more information about web application environments, click on **Info** button or open `http://localhost:8135/Welcome.action?info`.

![Web applications Info](https://cloud.githubusercontent.com/assets/1005780/5626631/21d6cd38-95b8-11e4-9832-d119311b1175.png)

## Deploy Java servlets

1) Open `webapps` sub-folder in application folder.

2) Create new folder `product-catalog` or `restaurant-service` in `webapps`.

3) download war package of Java servlet: [Product catalog](https://sourceforge.net/projects/nordpos/files/product-catalog/) or [Restaurant service](https://sourceforge.net/projects/nordpos/files/restaurant-service/).

4) Extract content of war package to `product-catalog` or `restaurant-service` for deploy;

5) Open `./WEB-INF/lib` in web application folders and remove file `derbyclient-10.11.1.1.jar`. This is duplicate library of Derby Client.

6) Start NORD POS application.

7) Open `http://localhost:8135/product-catalog` or `http://localhost:8135/restaurant-service` for check deployed web applications.

If you need change database connection parameters:

8) Open in text editor `./WEB-INF/web.xml` and set `<context-param>` tags.

If you want add link into ROOT web page:

9) Open `./ROOT/WEB-INF/jsp/present.jsp` and add link into content layout:
```XML
    <stripes:layout-component name="content">
        <div class="ui-body">           
            <a href="http://www.nordpos.mobi">
                <img src="<c:url value='/image/logo.png' />" alt="NORD POS mobi"/>
            </a>           
            <p><fmt:message key="label.present" /></p>
            <a href="./product-catalog"
                           class="ui-btn ui-shadow ui-corner-all"
                           role="button">Product Catalog</a>
            <a href="./restaurant-service"
                           class="ui-btn ui-shadow ui-corner-all"
                           role="button">Restaurant Service</a>
        </div>
    </stripes:layout-component>
```

10) Restart NORD POS and refresh pages.

**READY**

![Web Apps Deploy](https://cloud.githubusercontent.com/assets/1005780/5649533/dae10880-96c0-11e4-9866-b5a1c161c05d.png)