Back to [[Home|Home]]

***

## Creating web app on Azure with SQL support.
* Make sure you have account.
* Step 1: Navigate to `portal.azure.com`
* Step 2: From the side menu select `New`
* Step 3: Search for `WebApp + SQL` suggestion

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-web-app.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-web-app.png" />
</a>

***

* If you already have configured service plan, you can choose it and work with it. Otherwise you should create one for `free`.
* Once you have found and choose the `Web App + SQL` option... on the next screens just follow the steps.
* Step 1: Clicked on `Create` button
* Step 2: Give meaningful name for your app
* Step 3: Choose `App Service plan/Location` option and hit `Create new`

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-app-service-plan.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-app-service-plan.png" />
</a>

***

## Once you give meaningful name for your app service plan, be sure that you've select `F1 Free` tier. Otherwise you might be charged some cash.

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-free-tier.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-free-tier.png" />
</a>

***

## We will benefit from the free SQL Server and DB support in Azure.
* Step 1: Select `SQL Database` option. If you already have db created you might want to use it
* Step 2: Hit the f*ucking `Create a new database`
* Step 3: Give meaningful name for you database

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-database.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-database.png" />
</a>

***

* Step 1: `Create a new database` - you have selected it already.
* Step 2: Choose `Target server`. If you already have server created you might want to use it 
* Step 3: Once you choose `create a new server` be sure to fulfill the form correctly. Remember your `Server admin login` and `Password` fields. You will need them for your DB connection string

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-server.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create-server.png" />
</a>

***

## If you configured your server as needed the next step is just a peace of cake
* Step 1: Choose `Pricing tier`
* Step 2: Make sure you've selected the `Free` offer
* Step 3: Click the f*cking `Apply` button

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-db-pricing-tier.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-db-pricing-tier.png" />
</a>

***

## At the end your final move will be something like on the picture below. Wait few minutes until your service is created. You can access your app from your portal Dashboard

<a href="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create1.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/PU-DB-Apps-with-EF/master/useful-things/web-app-on-azure/azure-create1.png" />
</a>

***