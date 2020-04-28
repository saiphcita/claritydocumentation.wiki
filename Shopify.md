# This wiki explains how to add clarity tracking to your Shopify website.

## Step 1

Copy the Tracking code from the clarity dashboard:
[Clarity Dashboard](https://clarity.microsoft.com/)

## Step 2

Within your Shopify dashboard, click on **Online Store**.
![](img/menu_editor.jpg)

## Step 3

Click on **themes**

![](img/edit_head.jpg)

## Step 4

Click on the **Actions** button on the top right, next to Customize and choose **Edit Code**.

## Step 5

Under **Layout**, select **theme.liquid**.

## Step 6

Scroll down the page until you find the following tag: **</head>**.

## Step 7

Add the Tracking code for clarity, just before the **</head>** tag.

## Step 8

Click **Save** to apply the changes.

## Step 9

Open **Settings** on the left side Menu

## Step 10

Click on **Checkout**

## Step 11

Scroll down until you reach the **Additional Scripts** box. Add the Tracking code for clarity.

## Step 12

Click **Save**

## Step 13

Clarity is installed! lets verify the installation:

go to your Wordpress home site, open the developers console tools, by right clicking the page, and select inspect element. Go to the network tab, 

![](verify_upload.jpg)

You should see tha clarity tracker sending events
