# Splunk Interfacing Guide

## Table of Contents

- [Login via Heimdall](#login-via-heimdall)
- [Splunk Set Up](#splunk-set-up)
- [Splunk Data](#splunk-data)
- [Splunk Indexes](#splunk-indexes)

## Login via Heimdall

Accessing a Splunk instance from Heimdall requires the input of the following information:

- `username`: A qualified username recognized by the referenced Splunk instance.
- `password`: A qualified password recognized by the referenced Splunk instance.
- `hostname`: The domain name for the desired Splunk instance. Include port number if available.
- `index`: A valid index name within the referenced Splunk instance. [See section 'Splunk Indexes' for more details](#splunk-indexes)

An example of a valid login request in Heimdall:

<img width="1201" alt="login" src="https://github.com/mitre/heimdall2/assets/106095667/06074c12-c255-464e-ac08-038d8c1ce336">

## Splunk Set Up

The default configuration for a Splunk instance can result in data loss or interfacing errors when communicating with Heimdall. It is highly recommended to [change these default configurations as specified here](https://github.com/mitre/saf/wiki/Splunk-Configuration).

If you are using a dockerized Splunk service, [see here for instructions to modify your default Splunk configurations](https://github.com/mitre/heimdall2/wiki/Heimdall-Interface-Connections#splunk).

## Splunk Data

The Splunk platform accepts any type of data. In particular, it works with all IT streaming and historical data. The source of the data can be event logs, web logs, live application logs, network feeds, system metrics, change monitoring, message queues, archive files, and so on.

## Splunk Indexes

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