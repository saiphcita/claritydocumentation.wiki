These steps only apply to WooCommerce on a WordPress site. 

 

## Step 1 

Copy the [Clarity tracking code](https://clarity.microsoft.com/) from the dashboard. 

 

## Step 2 

Sign in to your WordPress admin site. Select **Appearance > Theme Editor**. 

 

![menu_editor png](https://user-images.githubusercontent.com/1920117/87069822-7e5a4600-c1dd-11ea-9d65-c5460c78d16f.jpg) 

 

 

## Step 3 

Select **header.php**.  

 

![edit_head png](https://user-images.githubusercontent.com/1920117/87069818-7b5f5580-c1dd-11ea-92d4-56ed756a32d3.jpg) 

 

## Step 4 

Paste the Clarity tracking code just before the **</head>** tag. 

 

## Step 5 

The Clarity tracking code is now installed. 

To verify it's working:

* Go to your WooCommerce site 
* Open the Developers Console Tools by right clicking the page 
* Select Inspect element 
* Go to the network tab
* You should see the Clarity tracker sending events 
* You should see the Clarity tracker sending events

![verify_upload png](https://user-images.githubusercontent.com/1920117/87069825-7ef2dc80-c1dd-11ea-9dd9-e1730ab939c6.jpg)

