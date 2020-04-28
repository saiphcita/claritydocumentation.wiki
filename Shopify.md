# This wiki explains how to add clarity tracking to your Shopify website.

## Step 1

Copy the Tracking code from the clarity dashboard:
[Clarity Dashboard](https://clarity.microsoft.com/)

## Step 2

Within your Shopify dashboard, click on **Online Store**.


## Step 3

Click on **themes**

![](https://user-images.githubusercontent.com/1920117/80529650-62c0fc80-895d-11ea-933d-7d8284eff77f.png)

## Step 4

Click on the **Actions** button on the top right, next to Customize and choose **Edit Code**.

![](https://user-images.githubusercontent.com/1920117/80529651-62c0fc80-895d-11ea-90c7-d5fd4fc30eed.png)

## Step 5

Under **Layout**, select **theme.liquid**.

![3theme](https://user-images.githubusercontent.com/1920117/80529639-60f73900-895d-11ea-94c6-ab6490fb1a98.png)

## Step 6

Scroll down the page until you find the following tag: **</head>**.

![4headscript](https://user-images.githubusercontent.com/1920117/80529641-618fcf80-895d-11ea-8f10-e4f4b11a625c.png)

## Step 7

Add the Tracking code for clarity, just before the **</head>** tag.

![5ClarityScript](https://user-images.githubusercontent.com/1920117/80529643-618fcf80-895d-11ea-874b-ffada4e1cdb4.png)

## Step 8

Click **Save** to apply the changes.

## Step 9

Open **Settings** on the left side Menu

![6sett](https://user-images.githubusercontent.com/1920117/80529645-62286600-895d-11ea-9239-2d0dad352024.png)

## Step 10

Click on **Checkout**

![7checkout](https://user-images.githubusercontent.com/1920117/80529647-62c0fc80-895d-11ea-869a-28df03d579f0.png)

## Step 11

Scroll down until you reach the **Additional Scripts** box. Add the Tracking code for clarity.

![8script](https://user-images.githubusercontent.com/1920117/80529648-62c0fc80-895d-11ea-9d08-afd5aca3bff8.png)

## Step 12

Click **Save**

## Step 13

Clarity is installed! lets verify the installation:

go to your Wordpress home site, open the developers console tools, by right clicking the page, and select inspect element. Go to the network tab, 

![](verify_upload.jpg)

You should see tha clarity tracker sending events
