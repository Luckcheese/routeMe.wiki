This project needs two Google Api Keys and they can be created on the [Google Cloud Console](https://console.cloud.google.com/home/dashboard).

One key will be used by the **Maps and Places APIs**, while the other will be used by the **Directions API**.

Follow these steps to create them:
1) On the [Google Cloud Console](https://console.cloud.google.com/home/dashboard) create a new project or choose an existing one;

1) Go to **menu** -> **APIs & Services** -> **Credentials**

1) Click on **Create Credentials** -> **API key**

1) Repeat step 3 as the project will need two keys!

1) Edit one of the keys to be the one used by the **Maps and Places API**

    1) Give a good name for it

    1) Select **Android apps** on **Applications restrictions**

    1) Follow the tutorial **How do I restrict my API key to specific Android applications?**, shown on this page, to get the certificate fingerprint of your application's signing key

    1) Click on **ADD AN ITEM** on **Restrict usage to your Android apps**

    1) Add **com.luckcheese.b2w** as the **Package name** and the fingerprint you get on step 5.iii on **SHA-1 certificate fingerprint**

    1) Save the key

1) Edit the other key to be the one used by the **Directions API**

    1) Give a good name for it

    1) Select **IP addresses (web servers, cron jobs, etc.)** on **Application restrictions**

    1) Find out your external IP address and add it on **Accept requests from these server IP addresses**

    1) Save the key

1) Create a new XML file on **$PROJECT_ROOT/app/src/main/res/values** and add this content:
    ```
    <resources>
        <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">{the Maps and Places API key}</string>
        <string name="directions_api_key" templateMergeStrategy="preserve" translatable="false">{the Directions API key}</string>
    </resources>
    ```

After this, you need to allow these APIs to be used by your project. Still on the [Google Cloud Console](https://console.cloud.google.com/home/dashboard), follow these steps:

1) Go to **menu** -> **Library**

1) Search by and enable the following libraries:

    1) Maps SDK for Android

        Needed to show the Map on the application

    1) Places API

        Used to allow user to use the search bar and look for places and addresses

    1) Directions API

        Need to draw a route between user location and searched place

Every new kew needs about 10 minutes to start working. Any test before this will probable return a "Key is expired" error