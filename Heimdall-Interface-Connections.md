>[!NOTE]
> Heimdall provides interfaces to several Systems/Applications for the purposes of automation retrieval of Cybersecurity scan results.<br>
> Documented here is the `how-to` establish connectivity with the interfaces provided by the Heimdall infrastructure.<br><br>
> _**For additional interfaces please contact the SAF team at**_ [Request Heimdall Interface Connection](mailto:opensource@mitre.org?subject=Request%20Heimdall%20Interface%20Connection)

>[!IMPORTANT]
> Both Splunk and Tenable.SC require a connection variable containing the external host URL to be properly configured prior of deploying Heimdall.<br>
> **See [External Interface](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#external-interfaces) for additional information**

***
<details>
  <summary><h2>Splunk</h2></summary>

### Splunk Interfacing Guide
### Table of Contents
- [Login via Heimdall](#login-via-heimdall)
- [Splunk Set Up](#splunk-set-up)
- [Splunk Data](#splunk-data)
- [Splunk Indexes](#splunk-indexes)
- [Splunk Docker Image](#splunk-docker-image)

### Login via Heimdall

Accessing a Splunk instance from Heimdall requires the input of the following information:

- `username`: A qualified username recognized by the referenced Splunk instance.
- `password`: A qualified password recognized by the referenced Splunk instance.
- `hostname`: The domain name for the desired Splunk instance. Include port number if available, default is 8089.
- `index`: A valid index name within the referenced Splunk instance. [See section 'Splunk Indexes' for more details](#splunk-indexes)

An example of a valid login request in Heimdall:

<img width="1201" alt="login" src="https://github.com/mitre/heimdall2/assets/106095667/06074c12-c255-464e-ac08-038d8c1ce336">

### Splunk Set Up

The default configuration for a Splunk instance can result in data loss or interfacing errors when communicating with Heimdall. It is highly recommended to [change these default configurations as specified here](https://github.com/mitre/saf/wiki/Splunk-Configuration).

To use a Splunk Docker Image for the purpose of testing the interface, reference the instructions provided in the [Splunk Docker Image](#splunk-docker-image) section.

### Splunk Data

The Splunk platform accepts any type of data. In particular, it works with all IT streaming and historical data. The source of the data can be event logs, web logs, live application logs, network feeds, system metrics, change monitoring, message queues, archive files, and so on.

### Splunk Indexes

An index in Splunk serves as a repository for data. When raw data is added to Splunk, it indexes the data (i.e., uses the data to update its indexes) and creates events for later reference.

For uploading or downloading data, Heimdall can only interface with Splunk by interacting with valid user-specified indexes. It is recommended to use a dedicated index (e.g., hdf) specifically for HDF files for easier data management.

To create an index using the Splunk GUI: 

1. Go to `Settings`

<img width="1792" alt="index1" src="https://github.com/mitre/heimdall2/assets/106095667/8584e9f2-8fff-4055-b541-6e8d49116c5b">

2. Go to `Indexes`

<img width="1792" alt="index2" src="https://github.com/mitre/heimdall2/assets/106095667/6bda3f1d-6e26-4076-8c0c-e7a575edf423">

3. Press the `New Index` button

<img width="1792" alt="index3" src="https://github.com/mitre/heimdall2/assets/106095667/64906599-d2e2-4854-8063-afa9782ff682">

4. Fill out the fields for your new index

<img width="1792" alt="index4" src="https://github.com/mitre/heimdall2/assets/106095667/9f5b0c22-798f-412b-bab1-266a7606e5f2">

5. Press the `Save` button

<img width="1792" alt="index5" src="https://github.com/mitre/heimdall2/assets/106095667/e372dd5c-a8cf-46f7-aeeb-4736a48fc997">

6. Your new index should now appear in the index list
<img width="1792" alt="index6" src="https://github.com/mitre/heimdall2/assets/106095667/1bf23695-2312-4b11-ae80-769f36b7c7ce">



### Splunk Docker Image

These instructions are for creating a `Splunk Docker Container` and connecting to Heimdall Lite for interface testing.

#### Set Up Heimdall Lite and the Splunk Enterprise Container
1. To install and run Heimdall Lite in `Development Mode` following these steps:
    - **Step 1**. Retrieve the repository from GitHub using the following command:
      ```
      git clone https://github.com/mitre/heimdall2
      ```
    - **Step 2**. Navigate to the Heimdall2 repository directory and run the following command to install the necessary packages:
      ```
      yarn install
      ```
    - **Step 3**. Use the following command in the Heimdall2 directory to start up `Development Mode`:
      ```
      yarn start:dev
      ```
    ***NOTE***: [For additional instructions reference the official documentation for Heimdall2](https://github.com/mitre/heimdall2#for-developers).

2. [Install Docker](https://docs.docker.com/get-docker/).

3. To set up and run a Splunk Enterprise container follow these steps:
    - **Step 1**. Pull the latest official Splunk Enterprise image using the following command:
      ```
      docker pull splunk/splunk:latest
      ```
    - **Step 2**. Create a `default.yml` file with the following content. These [custom configurations](https://github.com/mitre/saf/wiki/Splunk-Configuration) are used to allow the generated Splunk Enterprise container to connect to the Heimdall Lite instance.
      ```
      splunk:
        conf:
          - key: limits
            value:
              directory: /opt/splunk/etc/system/default
              content:
                kv:
                  limit: 10000000
                  maxchars: 1000000
          - key: props
            value:
              directory: /opt/splunk/etc/system/default
              content:
                HDF2Splunk:
                  SHOULD_LINEMERGE: false
                  EVENT_BREAKER_ENABLE: true
                  EVENT_BREAKER: ([\n]+)
                  TRUNCATE: 0
          - key: server
            value:
              directory: /opt/splunk/etc/system/default
              content:
                httpServer:
                  crossOriginSharingPolicy: "*"
                  crossOriginSharingHeaders: "*"
                  disabled: 0
      ```
      ***NOTE***: The default.yml content is used to modify the appropriate `splunk` configuration. The `key:` tags specify the file to modify and the `directory:` tag specifies the file location.

    - **Step 3**. Create a Splunk Enterprise container using the following command, replace `<PASSWORD>` with a [Splunk Enterprise compliant password](https://docs.splunk.com/Documentation/Splunk/latest/Security/Configurepasswordsinspecfile) and specify the path to the `default.yml` file.

        - OSX/Linux:
          ```
          sudo docker run -d -p 8000:8000 -p 8089:8089 -e 'SPLUNK_START_ARGS=--accept-license' -e 'SPLUNK_PASSWORD=<PASSWORD>' -v '/ENTER/PATH/TO/default.yml:/tmp/defaults/default.yml' splunk/splunk:latest
          ```
        - Windows:
          ```
          docker run -d -p 8000:8000 -p 8089:8089 -e "SPLUNK_START_ARGS=--accept-license" -e "SPLUNK_PASSWORD=<PASSWORD>" -v "ENTER\PATH\TO\default.yml:/tmp/defaults/default.yml" splunk/splunk:latest
          ```
        Command breakdown:
        - `-d` start the docker deamon. When combined with `docker run -d [other options] <image_name>` it runs the container in the background
        - `-p 8000:8000 -p 8089:8089` exposes a port mapping from the host's 8000 and 8089 ports to the container's 8000 (user friendly frontend) and 8089 (REST API access) ports respectively.
        - `-e 'SPLUNK_START_ARGS=--accept-license'` accepts the license agreement. This must be accepted to start up the container.

        - `-e 'SPLUNK_PASSWORD=<PASSWORD>'` sets the password for the `admin` user.

        - `-v` mount a volume (absolute paths needed). We can use `%cd%` (windows) or `$PWD` (OSX/Linux) to specify the current directory. In the given example `'/ENTER/PATH/TO/default.yml:/tmp/defaults/default.yml'` mounts the `default.yml` file onto the container which then adjusts the default configuration files according to the specified settings in `default.yml`.

    - **Step 4**. Docker should now be starting up the container. Use the command `docker ps` to check the status of the container. When the container's status is `healthy`, it is ready to use.

    - **Step 5**. Access `http://localhost:8000` and `https://localhost:8089` to ensure that the Splunk Enterprise container is accessible from your host ports. Log in on `http://localhost:8000` to access the Splunk Enterprise web interface.

    ***NOTE***: [For additional instructions reference the official documentation for Splunk in Docker](https://hub.docker.com/r/splunk/splunk/).

#### Connecting Heimdall Lite to the Splunk Enterprise Container

1. Disable CORS on your browser. This can be achieved with Google Chrome using the following command to open a CORS-disabled tab:

    - Windows:
      ```
      "C:\Program Files\Google\Chrome\Application\chrome.exe" --disable-web-security --disable-gpu --user-data-dir=%LOCALAPPDATA%\Google\chromeTemp
      ```
    - OSX:
      ```
      open -n -a /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --args --user-data-dir="/tmp/chrome_dev_test" --disable-web-security
      ```
    - Linux:
      ```
      google-chrome --disable-web-security
      ```

2. Access Heimdall Lite by going to `localhost:8080`. Click on the `Splunk` tab on the left of the interface.

3. Enter your credentials for the Splunk Enterprise container. Unless you are specifically targeting a certain user, use: username `admin`, password set in the previous section, and hostname `https://localhost:8089`.

4. Heimdall Lite should now connect and display the contents of the Splunk container.

***NOTE***: If you receive an `Error: Login timed out. Please check your CORS configuration or validate you have inputted the correct domain`, you most likely have an issue related to CORS. Ensure that CORS is disabled on your browser or recreate your Splunk container using the provided default.yml.

</details>

<details>
  <summary><h2>Tenable.SC</h2></summary>

### Table of Contents
- [Login via Heimdall](#login-to-tenablesc)
- [Import Scans into Heimdall](#import-scans-from-tenablesc)
- [Content Security Policy Configuration](#content-security-policy-configuration)
- [CORS Configuration](#tenablesc-cors-configuration)

### Login to Tenable.SC

Accessing a Tenable.sc instance via the Heimdall interface requires API Key Authorization as an authentication method for Tenable.sc API requests.

The Allow API Keys toggle must be enable in the tenable.sc Security Settings to allow users to perform API key authentication. Then, users can generate API keys for themselves or for other users. API keys include an access key and secret key that must be used together for API key authentication. For
more information, see Enable API Key Authentication and Generate API Keys.

Once the API Keys are available authenticate to tenable.sc by providing the following information:

- `Access Token`: The user API Key generated by the tenable.sc instances being accessed.
- `Secret Token`: The user API Secret generated by the tenable.sc instances being accessed.
- `Hostname`: The tenable.sc host secure URL optionally follow by the port (default is 443).

![image](https://github.com/mitre/heimdall2/assets/13986875/5e87c53e-66d7-4cea-a4ff-d2c1051bdf19)

### Import Scans from Tenable.SC
To download scans from the tenable.sc select one of the options `Today's`, `30 Days`,  `60 Days`, or `90 Days`.

To load available scans select the scans and click on the into Heimdall click on the `Load Selected` icon

![image](https://github.com/mitre/heimdall2/assets/13986875/7f06f019-1b4a-44d0-9d85-641258320dbc)

### Content Security Policy Configuration
Heimdall uses Content Security Policy ([CSP](https://developer.mozilla.org/en-US/docs/Glossary/CSP)) as an added layer of security that helps detect and mitigate Cross-Site Scripting ([XSS](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting)) and data injection attacks. 

For this reason there is a need to explicitly specify the Tenable.SC URL(s) in the `TENABLE_HOST_URL` environment variable within the configuration file (.env) during deployment of Heimdall Server.  Additionally, the list of URLs in that variable serve as an allowlist for the backend proxy configuration.

### Tenable.SC CORS Configuration
Heimdall Server proxies the API requests through the server backend logic, which then forwards the request to the external API. This way, the browser makes requests to the same origin (the Heimdall server), thus avoiding CORS restrictions (see [No CORS FLOW (Heimdall-Server)](#no-cors-flow-heimdall-server) diagram).

Heimdall Lite is a web-based application therefore it is subjected to Cross-Origin Resource Sharing (CORS), the browser security feature that controls whether a web page can access resources from a different domain (where Heimdall-Lite is running) than its own (see [CORS FLOW (Heimdall-Lite)](#cors-flow-heimdall-lite) diagram).

In order to allow Heimdall-Lite to connect to a Tenable.SC instance CORS need to be properly configure, see the table below for the best approach for your deployment environment.

CORS Configuration Summary
Approach | Where to Configure | Who Controls It | Can Fix CORS? | Recommended for Production?
-- | -- | -- | -- | --
Enable CORS on Tenable API | `https://tenable.example.net` server headers | Tenable (external vendor) | ✅ Yes | ✅ Best if possible
Backend Proxy via App Server | App server on `https://api.example.com` (same origin as frontend) | You (your own server) | ✅ Yes | ✅ Yes
Third-party CORS Proxy | Use e.g. https://cors-anywhere.com in frontend fetch URLs | Third party | ✅ Temporarily | ❌ No (for dev only)
Browser CORS Extension | Dev machine’s browser | Developer only | ✅ Locally | ❌ No
no-cors fetch mode | Frontend JavaScript (fetch call) | You | ❌ Limited | ❌ No

For information on how to enable [open access across domain boundaries](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing), please reference the [CORS Enabled W3C wiki](https://www.w3.org/wiki/CORS_Enabled).

To temporarily disable CORS for local development, you can use a browser [extension](https://www.bannerbear.com/blog/what-is-a-cors-error-and-how-to-fix-it-3-ways/#solution-3-bypass-the-error-using-a-browser-extension) like `CORS Unlock`.

It is also possible to start Google Chrome on Windows with CORS temporarily disabled by starting the browser with web security disabled.

Create a short cut, in the "Type the location of the item:" text box enter the following command:
```
  "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --user-data-dir="C:/Chrome dev session" --disable-web-security"
 ```

#### No CORS FLOW (Heimdall-Server)

![cors_servers_configuration-server-based drawio](https://github.com/user-attachments/assets/52b0068a-1985-435b-866a-aa54b68d1d2d)

#### CORS FLOW (Heimdall-Lite)

![cors_servers_configuration-browser-based drawio](https://github.com/user-attachments/assets/05da6b93-84df-41d7-9359-81c1865a24a6)

</details>

<details>
  <summary><h2>AWS S3</h2></summary>

### Table of Contents
- [AWS Login via Heimdall](#login-to-aws)
- [Import Scans into Heimdall](#import-scans-from-s3)
- [CORS Configuration](#aws-cors-configuration)

### Login to AWS

Accessing an AWS S3 bucket via the Heimdall interface requires the input of the following information:

![image](https://github.com/mitre/heimdall2/assets/13986875/584b5a5e-0de5-4f70-b43e-292c13e0fac3)

- `User Account Access Token`: The access key for an AWS account.
- `User Account Secret Token`: The secret access key for the same AWS account.
- `Bucket Region`: The region name where the bucket is located, defaults to us-east-1.

You can then choose to log in via one of two different ways:

- `Basic Login`: Allows for the connection to occur without using multi-factor-authentication (MFA) if the account doesn't have MFA set up or if it has the appropriate permissions set.
- `MFA Login`: Allows for the connection to occur while using multi-factor-authentication (MFA).

<img width="1065" alt="image" src="https://github.com/mitre/heimdall2/assets/2015821/049cd9d9-4b15-4065-8c85-59932ad643c2">

If you do an MFA login, you will also need to supply the following information:

- `MFA Token`: The MFA token that is generated by your MFA device.
- `MFA Device ARN`: The identifier for the MFA device.  Should be in the form of `arn:aws:iam::ACCOUNT_NUMBER:mfa/DEVICE_NAME`.  If you do not supply one, it is assumed that the device's name is the same as the AWS user's name.

<img width="1072" alt="image" src="https://github.com/mitre/heimdall2/assets/2015821/3c00e6e6-fc05-47a5-8ca7-d828d00865f5">

Lastly, you will need to provide the bucket name and choose which files to import.  After you type in a bucket name and search, you will see files show up in the list so long as the bucket name is correct and contains files.

- `Bucket name`: The bucket name containing scans to be imported into Heimdall

### Import Scans from S3
To download scans from the S3 bucket click on the download icon 
![image](https://github.com/mitre/heimdall2/assets/13986875/da933759-876c-43fd-9571-2c18664e67de)

To load available scans into Heimdall click on the 
![image](https://github.com/mitre/heimdall2/assets/13986875/861f8231-c086-4ac1-9d4c-bbd8f7acc6d2)
icon next to the appropriate entry

![image](https://github.com/mitre/heimdall2/assets/13986875/48a2bc05-8a46-48f4-9284-9c94ca75ca3a)


### AWS CORS Configuration
In order to allow Heimdall to connect to an AWS S3 bucket, we need to [add a Cross-Origin Resource Sharing policy](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html) within the AWS Console.
Some examples on how to accomplish is provide in the [CORS configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html#cors-example-1) web page

The following rule configuration is sufficient, however the allowed origin attribute (AllowedOrigins) needs to reflect the domain where Heimdall is deployed.
```
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET",
            "HEAD"
        ],
        "AllowedOrigins": [
            "https://heimdall.your.site.here/"
        ],
        "ExposeHeaders": [],
        "MaxAgeSeconds": 3000
    }
]
```

</details>